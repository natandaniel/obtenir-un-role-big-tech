# Lacunes : LLM et Spring AI

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Température inconnue : génération jeton par jeton, tirage au sort, `top_k`, `top_p` | Kata 6, 2 déc. | Expliqué en séance ; note N22, cartes Anki |
| Qui décide d'une option absente de la requête : attribuée à Spring Boot, alors que c'est le serveur (Ollama) | Kata 6, 2 déc. | Note N22 ; réflexe : ce qui ne part pas dans la requête n'est pas décidé par le client |
| Preuve de cause : retirer la source supposée plutôt que changer sa valeur | Kata 6, 2 déc. | Note N21, carte « méthode » |
| Qui remplit un champ : une date mise dans le record que renvoie le modèle, alors qu'elle appartient au code | Agent analyste, 5 déc. | Réflexe : un champ du record = un choix du modèle |
| Décision oubliée dans le record (requête seule) alors qu'elle avait été trouvée le 28 nov. ; enum d'abord nommée d'après la requête et non d'après la réponse | Agent analyste, 5 déc. | Journal de l'agent analyste |
| Explication qui reformule la question au lieu d'exposer les choix d'interprétation ; ce que lit le responsable (« je ne sais pas ») | Agent analyste, 5 déc. | Expliqué en séance ; question n° 11 du journal |
| Ambiguïté : `CLARIFICATION` choisie pour la constance, alors que la constance vient des conventions écrites dans le prompt | Agent analyste, 5 déc. | Journal de l'agent analyste |
| Prédiction donnée sans sa raison (deux fois : « a », « oui ») : une prédiction sans mécanisme ne s'apprend pas, juste ou fausse | Kata 7, 8 déc. | En séance : chaque prédiction s'accompagne de son « parce que » |
| Cru que l'advisor voit le message déjà complété de la consigne de format ; `responseEntity` désigné comme celui qui la colle, alors qu'il la dépose dans le contexte et que le dernier maillon de la chaîne l'ajoute | Kata 7, 8 déc. | Note N26, cartes ; expérience faite le 9 déc. : prédiction juste et justifiée |
| Rôle de la réponse du modèle donné comme `system` au lieu d'`assistant` ; historique d'abord réduit au seul premier message user | Kata 8, 9 déc. | Note N28, cartes llm-037 ; retrouvé juste après une piste |
| Cru que l'ordre d'écriture dans `defaultAdvisors(a, b)` fixe l'ordre des advisors, alors que seul `getOrder()` compte | Kata 8, 9 déc. | Note N27, carte llm-035 ; réflexe : chercher la valeur d'ordre, ne pas la supposer |
| Modifications faites dans la classe du kata précédent (copie de même nom dans un autre paquet) | Kata 8, 9 déc. | Réflexe : vérifier le paquet du fichier ouvert avant d'éditer |
| Cru que la sortie native corrigerait les décisions fausses, en invoquant l'ordre des champs (déjà le bon) ; forme et fond non distingués | Agent analyste, 12 déc. | Note N29, cartes llm-042 et 043 ; réflexe : que connaît le garde-fou ? |
| Consigne de format ajoutée par Spring AI au message `user` non reconnue, alors qu'elle avait été vue dans le journal HTTP du kata 5 | Agent analyste, 12 déc. | Expliqué sur la requête du kata 5 ; notes N2 et N18 |
| Prédictions sur les cas fragiles : « je ne sais pas » à plusieurs reprises, puis « tout peut changer », qui ne peut pas se révéler faux | Agent analyste, 12 déc. | En séance : découper (d'abord le mécanisme, puis les cas) ; une prédiction nomme des cas et sa raison. Note N30 |
| Épreuve à blanc : règles métier de l'énoncé (critères de gravité, numéro seulement s'il est cité, remboursement seulement s'il est demandé) non transmises au modèle ; l'énoncé ne l'exigeait pas explicitement | Épreuve, 12 déc. | Réflexe : le modèle ne suit que les règles qu'il reçoit ; reprise de l'épreuve |
| Contrôle du numéro de commande écrit comme une assertion de test (comparé à la valeur attendue), pas comme un garde-fou du service, qui ne connaît que l'entrée et la sortie | Épreuve, 12 déc. | Reprise de l'épreuve ; note N11 |
| Oui ou non typé en `String` : le schéma ne contraint plus la valeur | Épreuve, 12 déc. | `boolean` |
| Flux : API de `Flux` non maîtrisée, jamais pratiquée en kata (lecture seule le 24 nov.) ; `subscribe(…)` puis `blockLast()` sur le même `Flux` = deux abonnements, donc deux requêtes HTTP payées | Épreuve, 12 déc. | Kata de flux avant la reprise de l'épreuve ; note N6 |
| Mémoire en réglage par défaut sans identifiant de conversation sur les appels synchrones ; question de suivi non faite | Épreuve, 12 déc. | Note N28 ; reprise de l'épreuve |
| Valeur fixe (nom de la boutique) passée à chaque appel au lieu d'un paramètre par défaut ; advisor sans test du `null` | Épreuve, 12 déc. | Notes N25 et N26 |

## Ce qui marche
- Spring AI : chaîne `ChatClient` → `Prompt` → `ChatModel` → `ChatResponse` reconstituée après une seule lecture (1er déc.).
- Spring AI : prédictions justes avant exécution (schéma en A et en C, `List.class` contre `ParameterizedTypeReference`) ; distingue seul l'envoi d'une contrainte de son application, et en déduit la preuve (1er déc.).
- Voit seul qu'un champ absent d'une `Map` donne un `null` qui peut éclater plus loin (1er déc.).
- Kata 6 écrit seul (2 déc.) : template paramétré, délimiteurs et options trouvés dans la documentation, sans aide sur l'API ; options portables choisies d'emblée.
- Contradiction entre un exemple et le schéma repérée seul ; source de `MEUBLE` trouvée seul ; prédiction juste sur `maxTokens` (raison de fin, jetons, exception) (2 déc.).
- Agent analyste (5 déc.) : défense en profondeur vue seul (une permission peut changer par erreur) ; coût d'une description structurée constaté seul en écrivant la logique de la n° 10, logique SQL juste ; mois renvoyé par `current_date` en UTC trouvé juste ; date du jour passée en paramètre trouvée seul pour rendre les tests reproductibles ; prompt sorti du code d'emblée ; `@Value` sur `Resource` trouvé dans la documentation ; prompt vérifié avec `journal-http` avant de juger la réponse.
- Kata 7 (8 déc.) : découpage réglages par défaut / valeurs par appel juste du premier coup, date du jour exclue des réglages par défaut avec la bonne raison ; méthodes `default…` et advisor (`CallAdvisor`, `nextCall`, jetons) écrits seul ; contexte retrouvé avec un indice.
- Kata 8 (9 déc.) : modèle sans état et liste complète du fil (avec un indice) trouvés ; prédiction juste et justifiée sur l'advisor placé avant le dernier maillon ; mémoire de conversation écrite seul à partir de la documentation ; question pertinente sur la consigne de format dans l'historique ; `Ordered.HIGHEST_PRECEDENCE` trouvé juste ; constante passée en `static` seul.
- Agent analyste (12 déc.) : vu seul que deux choses avaient changé à la fois, et proposé de rétablir le texte pour isoler la contrainte ; trouvé seul que la variation à température 0 vient de la formulation ; reformulations valables du premier coup ; effet de l'explication écrite avant la décision prédit juste, avec un « à vérifier » ; cause de la régression trouvée seul (« elle part du principe que la demande est permise »).
- Épreuve à blanc (12 déc.), sans notes ni IA : client configuré par ses réglages par défaut, template du message système paramétré, advisor `CallAdvisor` des jetons autour de `nextCall`, `responseEntity` pour une seule requête, `@Schema(nullable = true)`, advisor de mémoire et `stream().chatClientResponse()` retrouvés.
