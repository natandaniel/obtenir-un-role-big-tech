# Lacunes : algorithmique

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| API Java sans autocomplétion (`String`, `Character`, collections) : `isLetterOrDigit`, `toLowerCase` encore cherchés le 4 déc. alors que leurs cartes existent | 125, 27 nov. et 4 déc. | Cartes `api-java`, enrichies à chaque problème ; les revoir chaque jour (5 min) |
| Erreurs de structure de boucle : condition d'arrêt, pointeur qui n'avance pas ; variables lues une fois avant la boucle au lieu de l'être à chaque tour | 125, 27 nov. et 4 déc. | Écrire le squelette d'abord (sauté le 4 déc.), puis dérouler un cas de 2 éléments |
| Coût caché en espace : `toCharArray()` copie la chaîne (O(n)) quand `charAt` suffit (O(1)) | 125, 4 déc. | Carte `api-java` ; annoncer l'espace auxiliaire avant de coder |
| Énoncé exact d'un invariant et argument de terminaison | 167, 29 nov. | Notes N3 et N4 des deux pointeurs |
| Justifier un mouvement des deux pointeurs : raisonné sur les indices déjà hors de la fenêtre (J' > J) au lieu des paires que le tour élimine (quand la somme dépasse la cible, toutes les paires (i', J) avec i' de I à J − 1 valent au moins `A[I] + A[J]`, donc trop) ; retrouvé avec deux pistes | Reprise du 167, 11 déc. | Phrase type à ajouter à la fiche des deux pointeurs ; ouverture de la reprise du 10 janv. |
| Condition de boucle qui ne tient que par la garantie de l'énoncé (`while (sum != target)` : sans solution, J sort du tableau) ; somme entretenue par un compteur incrémental au lieu d'être recalculée ; `else if` dont la condition est toujours vraie | 167, 11 déc. | Réflexe : `while (i < j)` et `return` dans l'égalité ; recalculer plutôt qu'entretenir un état |
| Espace constant appelé « linéaire » | 167, 11 déc. | Dire O(1) / O(n) et le nom exact (constant, linéaire) |
| Borne exacte d'un variant : « n tours » au lieu de n − 1, écart j − i confondu avec la taille du tableau | Variant du 167, 30 nov. | Phrase type du variant dans la fiche de la fenêtre glissante |
| Argument d'agrégat incomplet : la borne de `left` donnée, mais pas sa monotonie (il ne recule jamais), sans laquelle la borne ne prouve rien ; « `left` s'arrête à `right` » alors qu'il peut aller à `right + 1` (fenêtre vide) | Fenêtre glissante, 4 déc. | Phrase type de l'agrégat dans la fiche ; Cormen 17.1 |
| Prouver qu'un comptage est exact (partition par indice de fin) : vu sur un exemple de 3 éléments avant de le prouver en général | Fenêtre glissante (713), 30 nov. | Preuve en deux temps, couverture puis disjonction, dans la fiche |
| Décroche sur une preuve écrite avec des indices (l', r) | Fenêtre glissante (713), 30 nov. | Claude : exemple chiffré d'abord, puis une seule variable nommée en mots ; notation minimale |
| Hypothèse exacte d'une propriété : « ce sont des entiers » au lieu de « tous ≥ 1 » pour la croissance du produit | Fenêtre glissante (713), 30 nov. | Toujours citer la contrainte de l'énoncé qui rend la propriété vraie |
| Généralisation abusive : « premier élément ≥ k, donc aucune solution » | Fenêtre glissante (713), 30 nov. | Chercher un contre-exemple avant d'affirmer |

## Ce qui marche
- L'intuition algorithmique : approche juste trouvée seul sur le 125 et le 167.
- Le squelette avant le code : 7 minutes de codage sur le 167, contre 30 sur le 125.
- Reprise du 125 réussie seul en 18 minutes (contre 50 avec indices le 27 nov.) : les trois pièges de la première tentative évités (4 déc.).
- Reprise du 167 réussie seul en 29 minutes (11 déc.) : invariant « la solution reste dans [I, J] » énoncé juste, initialisation et un seul mouvement par tour justifiés, code accepté en 7 minutes d'écriture.
- Fenêtre glissante : l'idée de l'agrégat (borner le total des tours du `while`, pas chaque tour) trouvée seul ; coût constant par pas de la fenêtre fixe vu seul (4 déc.).
- L'exigence de preuve : repère seul que le cours LeetCode affirme sans prouver (30 nov.).
- Variant de boucle trouvé seul sur le 167 (30 nov.).
