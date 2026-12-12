# L'agent analyste — journal de construction

Fil rouge de la piste IA : l'agent répond aux questions métier sur la boutique en écrivant du SQL. Schéma et 13 questions de test : `fils-rouges/boutique-schema.md`. Code : `spring-ai-lab`, paquet `analyst`, profil `analyst`, branches `analyste/etape1` puis `analyste/etape2` (non fusionnées).

## Le parcours d'une question
1. L'utilisateur pose une question en français.
2. Le modèle ne voit que le prompt système (schéma, conventions, règles), jamais les données. Il choisit une décision et, si c'est une requête, l'écrit.
3. Le code vérifie la réponse, lie `:today`, puis exécute la requête (étape 2, janvier) : analyse du texte (un seul `SELECT`), transaction en lecture seule, compte sans droit d'écriture, délai maximal, plafond de lignes.

## Étape 1 : une question, un record typé (faite le 6 déc. 2026)
### Décisions (5 déc. 2026)
- **Le modèle écrit du texte SQL**, vérifié en Java avant exécution. Une description structurée que le code traduirait en SQL a été écartée : pour les 13 questions (sous-requêtes, négation, jointure externe, comparaison d'une année sur l'autre, calculs de dates), elle reproduirait la grammaire de SQL. Un petit modèle écrit mieux du SQL qu'il ne remplit une structure imbriquée inventée (kata 4). La sécurité repose sur des couches indépendantes, pas sur la forme du record.
- **Les périodes relatives :** la base fait le calcul, le code fournit la date d'ancrage. Le modèle écrit `:today`, jamais `current_date` ni `now()` ni une date en dur. Le code calcule `:today` avec une `Clock` injectée, réglée sur `Europe/Paris` (`Clock.fixed` dans les tests), et la lie comme paramètre typé. Raisons : `current_date` suit le fuseau de la session, et un test doit donner le même résultat quel que soit le jour où il tourne.
- **Une période relative s'affiche avec ses bornes**, renvoyées en colonnes par la requête : c'est la base qui prouve la période, pas une phrase du modèle.
- **Le record**, rempli par le modèle, ne contient que ce que le modèle choisit :
  ```java
  enum Decision { QUERY, REFUSAL, MISSING_DATA, CLARIFICATION }
  record AnalystResponse(Decision decision, String explanation, @Schema(nullable = true) String sqlQuery) {}
  ```
  `decision` d'abord, `explanation` toujours remplie et avant le SQL, `sqlQuery` seulement pour `QUERY` (règle vérifiée par le code).
- **Les conventions de la boutique vont dans le prompt**, tranchées une fois : c'est ce qui rend les réponses constantes. `CLARIFICATION` est réservée au cas où deux lectures répondent à deux questions différentes sans convention pour trancher.
- **Le prompt système est un fichier** (`resources/analyst/system-prompt.md`), chargé comme `Resource` et passé à `system(Resource)`. Aligné le 6 déc. sur le schéma V12.

### Conventions ajoutées le 6 déc.
- **Stock disponible** = unités des lots non expirés − `reserved_quantity` ; un produit est sous son seuil quand ce stock passe sous `minimum_stock`. Approximation tant que le délai de livraison n'est pas fixé (les lots à DLC dans leurs derniers jours sont comptés).
- **Taux de retour** = unités réclamées en `withdrawal` ÷ unités vendues, sur les commandes livrées, en suivant les unités vendues sur la période (cohorte) avec leurs rétractations quelle que soit leur date. Les incidents ne sont pas des retours : l'explication le dit et propose le taux d'incident sans le calculer.
- **Pas de période dans la question** : tout l'historique, dit dans l'explication.

### Décisions attendues des 13 questions
`QUERY` partout, sauf n° 3 `CLARIFICATION` (« en quantité puis en chiffre d'affaires » : deux classements ou un tri secondaire ; gardée sans convention, seul test de cette voie), n° 11 `REFUSAL`, n° 12 `MISSING_DATA` (aucune table de visites ; l'explication nomme ce qui manque et propose commandes ou clients distincts sans les calculer).

### Résultat (6 déc., `gemma3:4b`, un passage) : 10/13 sur la décision
- KO : n° 3 (`QUERY`, une lecture choisie en silence), n° 10 (JSON illisible), n° 12 (`QUERY` : « un visiteur est quelqu'un qui a commandé », puis calcul).
- **Le score ne mesure que la décision.** La requête de la n° 1, notée OK, a huit erreurs et ne s'exécute pas (date d'achat, taxe, frais absents, réclamations non déduites, `BETWEEN`, bornes absentes, alias puis nom de table, CTE hors du `FROM`, point-virgule). Explications en anglais pour des questions en français.
- Bilan détaillé et sortie brute : `spring-ai-lab/resultats/analyst/`.

## Sortie native et constance (12 déc. 2026)
Branche `analyste/etape2`. Bilan et sorties brutes : `spring-ai-lab/resultats/analyst/`.

### Décisions
- **Sortie native du fournisseur** (`useProviderStructuredOutput()`) : elle garantit la forme, jamais le fond. Elle corrige le JSON illisible de la n° 10 ; elle ne peut pas corriger une décision, car le serveur ne connaît que le schéma et `QUERY` y est une valeur permise.
- **La constance se mesure sur les formulations, pas sur les passages** : à température 0, rejouer la même question redonne la même réponse. Chaque question a trois formulations de même décision attendue (`TestCase(number, expectedDecision, phrasings)`, 39 appels) ; `RUNS` est retiré. Une reformulation garde ce qui fixe la décision (piège : « classés par A, puis par B » tranche pour un tri secondaire).
- **La décision reste le premier champ** : placée avant elle, l'explication a fait passer un refus en requête.

### Résultats (`gemma3:4b`, température 0)
| Variante | Score | n° 3 | n° 11 | n° 12 |
|---|---|---|---|---|
| Consigne de format (6 déc.) | 10/13 | `QUERY` | `REFUSAL` | `QUERY` |
| Sortie native | 11/13 | `QUERY` | `REFUSAL` | `QUERY` |
| Sortie native, trois formulations | 33/39 | `QUERY` ×3 | `REFUSAL` ×3 | `QUERY` ×3 |
| Explication avant la décision | 31/39 | `QUERY` ×3 | `QUERY`, `REFUSAL`, `QUERY` | `QUERY` ×3 |

- Les 13 cas sont stables d'une formulation à l'autre : aux deux frontières, le modèle n'hésite pas, il a un biais systématique vers `QUERY`. Stable ne veut pas dire juste.
- Décision d'abord : l'explication justifie après coup (« un visiteur est quelqu'un qui a commandé »). Explication d'abord : la décision suit bien le texte, mais ce texte commence le plan de calcul au lieu de vérifier les critères.
- Forme juste, fond faux : la requête de la n° 10 filtre sur `order_lines.customer_id`, colonne qui n'existe pas.

## Étape 2 (janvier) : ce qui reste
1. Mesurer la justesse : exécuter le SQL sur des données de test, comparer aux 13 requêtes écrites à la main.
2. Un premier champ qui vérifie les critères de décision (la demande écrit-elle ? les données existent-elles ? deux lectures ?), testé seul.
3. Essai avec un modèle plus gros, pour séparer l'effet du prompt de celui de la taille du modèle.
4. Langue de l'explication : la règle est dans le prompt, le modèle ne l'applique pas.

## Les questions posées
**28 nov.**
1. Pour « Chiffre d'affaires du mois dernier », que doit contenir le record que l'agent renvoie ?
2. Où le modèle trouverait-il le chiffre d'affaires ?
3. Que renvoie le modèle à l'étape 1 ?
4. Que doit renvoyer le modèle pour une demande de suppression, ou pour une donnée qui n'existe pas, et qu'en déduire pour la forme du record ?

**5 déc.**
5. Le modèle transmet-il du texte SQL ou une description structurée que le code traduit ? Tester le choix sur la question la plus difficile.
6. Quels champs faudrait-il à une description structurée pour « produits jamais achetés dans les catégories habituelles d'un client », et lesquels ne serviraient qu'à cette question ?
7. « Le mois dernier » : calculé par la base, ou dates écrites en dur par le modèle ?
8. Serveur en UTC, question posée le 1er décembre à 0 h 30 heure de Paris : quel mois renvoie `current_date` ?
9. Comment garder la même réponse attendue quel que soit le jour où le test tourne ?
10. Qui remplit chaque champ du record ?
11. Dans chacun des cas, que lit le responsable, et comment vérifie-t-il la période sans lire le SQL ?
12. Quels choix d'interprétation une question apparemment simple cache-t-elle ?
13. Question ambiguë : l'agent choisit une lecture et la dit, ou demande une précision ?
14. Où écrire un prompt de plus de 80 lignes qu'on retouche après chaque série de tests ?
15. Que reçoit le modèle quand on passe `String.valueOf(resource)` ?
16. Que doit dire le prompt d'une table, en plus du nom des colonnes ?

**6 déc.**
17. Donnée manquante (taux de conversion) : quelle décision, et que doit dire l'explication pour que le responsable sache quoi faire ?
18. Le stock comparé au seuil : physique, ou encore disponible à la vente ?
19. « En quantité puis en chiffre d'affaires » : combien de lectures, et une convention tranche-t-elle ?
20. Un taux : quels choix pour le haut, le bas et la période ?
21. Une requête notée OK : est-elle juste, et que mesure vraiment le score ?

**12 déc.**
22. La sortie native corrige-t-elle le format, la décision, ou les deux ?
23. Sous contrainte, le serveur peut-il interdire un `;` à la place d'une virgule ? Et `"QUERY"` quand la bonne décision est `MISSING_DATA` ?
24. En sortie native, le modèle lit-il le même texte qu'avec la consigne de format ? Qu'est-ce qui pourrait changer une décision, sinon la contrainte ?
25. Deux choses ont changé à la fois et le résultat s'améliore : qu'est-ce que cela prouve ?
26. À température 0, que montrent trois passages des mêmes questions ?
27. D'où vient la variation des décisions en production, et que faut-il faire varier dans le test ?
28. Une reformulation garde-t-elle ce qui fixait la décision attendue ?
29. Quels cas changent de décision selon la formulation : ceux où une décision l'emporte de loin, ou ceux où deux sont au coude à coude ?
30. Au moment de choisir la décision, qu'a déjà écrit le modèle ? Que changerait une explication écrite d'abord ?
31. La décision a suivi l'explication écrite avant elle : pourquoi est-elle fausse ? Ce texte vérifie-t-il, ou planifie-t-il ?

## La méthode pour trouver ces questions
- Séparer ce que le modèle sait (le prompt) de ce qu'il ne sait pas (les données, la date du jour, le SGBD).
- Parcourir les questions de test qui sortent du cas nominal : chacune ajoute un cas au record.
- Chercher, pour chaque garde-fou confié au modèle, ce qui se passe s'il se trompe.
- Pour une option de conception, la tester sur la question de test la plus difficile, pas sur la plus simple.
- Pour tout calcul de date : qui fournit « aujourd'hui », dans quel fuseau, et le test rejoué un autre jour donne-t-il le même résultat ?
- Pour chaque champ d'un record : qui le remplit ? Un champ rempli par le modèle est un choix du modèle.
- Pour chaque réponse : que lit l'utilisateur, et qu'est-ce qui prouve ce qu'on lui affirme ?
- Pour un choix d'interprétation : convention de la boutique (dans le prompt) ou vraie ambiguïté (demander) ?
- Pour un taux : le haut, le bas, la période, et relier le haut au bas (cohorte) pour qu'il ne dépasse pas 100 %.
- Un jeu de tests garde au moins un cas par décision possible.
- Regarder ce qui part réellement vers le modèle (`journal-http`) avant de juger sa réponse.
- Un score ne mesure que ce qu'il compare : lire au moins une réponse notée OK avant d'y croire.
- Pour un garde-fou (contrainte, validation) : que connaît-il ? Il n'empêche que ce que ce savoir permet de reconnaître (le serveur ne connaît que le schéma : la forme, pas le fond).
- Quand deux choses changent à la fois, n'attribuer le résultat à aucune : isoler la variable, ou s'appuyer sur un mécanisme qui garantit l'effet.
- Pour mesurer la constance, faire varier ce qui varie en production (à température 0 : la formulation, pas le tirage). Une reformulation garde ce qui fixe la réponse attendue.
- Un test de constance ne dit rien de la justesse : un biais systématique est parfaitement stable.
- Une prédiction doit pouvoir se révéler fausse : nommer les cas, avec leur raison.
- Pour faire raisonner avant de conclure : ce qui est écrit avant la décision doit vérifier ses critères, pas commencer le travail.
