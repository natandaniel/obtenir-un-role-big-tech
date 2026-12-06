# Notes — deux pointeurs

Une note par idée. Exemples neutres : compter les paires i < j d'un tableau trié dont la somme est < k ; trouver la paire dont la somme vaut une cible.

## N1. Pointeurs qui convergent
- Signal : tableau trié (ou triable), paires sous une condition de somme ou d'écart.
- Idée : `i` au début, `j` à la fin. Une seule comparaison tranche un groupe entier de paires, pas une seule paire.
- Somme ≥ k : `nums[j]` ne forme aucune paire valide avec les éléments restants, qui sont tous ≥ `nums[i]`. On l'écarte : `j--`.
- Somme < k : toutes les paires (i, j') avec i < j' ≤ j sont valides, soit `j − i` paires comptées d'un coup. `nums[i]` n'a plus rien à donner, puisque ses partenaires au-delà de j ont été écartés plus tôt : `i++`. `j` reste en place, car (i+1, j) n'est pas encore tranchée.
- À chaque tour, soit `i` avance, soit `j` recule : **un seul mouvement**, puis on compare de nouveau. La boucle tourne tant que `i < j`, puisqu'une paire demande deux indices distincts.

## N2. Complexité
- Force brute : n(n−1)/2 paires, donc O(n²) en temps et O(1) en espace.
- Deux pointeurs : l'écart `j − i` part de n − 1 et diminue d'exactement 1 à chaque tour. La boucle fait donc au plus n − 1 tours : O(n) en temps, O(1) en espace.
- C'est cet argument de l'écart qui diminue qu'on donne en entretien, plutôt qu'une analyse par cas.
- Espace : on compte l'espace auxiliaire (ce que l'algorithme ajoute), pas l'entrée.

## N3. Invariant de boucle (comptage)
- Énoncé : avant chaque tour, le compteur contient le nombre exact de paires valides qui ont au moins un indice hors de [i, j].
- Initialisation : i = 0 et j = n − 1, donc aucune paire n'est hors de [i, j], et le compteur vaut 0.
- Conservation : chaque tour fait sortir un indice de [i, j] après avoir traité toutes ses paires restantes, en les comptant ou en prouvant qu'elles sont invalides.
- Terminaison : quand i = j, toute paire a un indice hors de [i, i], donc le compteur contient la réponse.
- Piège : une propriété toujours vraie (« la somme est < k ou ≥ k ») n'est pas un invariant utile. L'invariant doit relier les variables de la boucle au résultat cherché.

## N4. Invariant de boucle (recherche)
- Énoncé : si la solution est (a, b), alors avant chaque tour i ≤ a < b ≤ j. La solution reste dans la fenêtre.
- Initialisation : la fenêtre est le tableau entier.
- Conservation : somme trop petite → aucune paire (i, j') avec j' ≤ j n'atteint la cible, donc a ≠ i et a ≥ i + 1 ; somme trop grande → symétrique pour b.
- Terminaison : l'écart j − i diminue à chaque tour et reste ≥ 1 tant que la solution est dans la fenêtre. Au pire, la fenêtre se réduit à (a, b) et la comparaison la trouve.
- Code : renvoyer dans la branche d'égalité ; après la boucle, signaler l'absence (exception), plutôt que `break` suivi d'un `return` des indices courants.

## N5. Rigueur de formulation
- Avec des doublons possibles, écrire « ≥ » et non « > ».
- Pour une condition stricte, écrire « reste < k », pas « ne dépasse pas k ».
- Nombre de paires tranchées par une comparaison : `j − i`, pas `j − 1`.

## Les questions qui mènent à la solution
1. Quelle est la force brute, et quelle est sa complexité en temps et en espace ?
2. Quelle propriété de l'entrée la force brute n'utilise-t-elle pas ?
3. Si la plus petite et la plus grande valeur ne vérifient pas la condition, que conclure sur toutes les paires qui contiennent la plus grande ?
4. Si elles la vérifient, que conclure sur toutes les paires qui contiennent la plus petite ?
5. Une fois un élément traité, quel pointeur bouge, et pourquoi l'autre reste-t-il en place ?
6. Quelle quantité diminue à chaque tour ? Elle donne le nombre de tours.
7. Avant chaque tour, que contient exactement le compteur, ou que sait-on de la position de la solution ?
8. Que renvoie le code s'il n'y a pas de solution ?

## Reste à voir
- Pointeurs dans le même sens (lecture et écriture), et deux tableaux parcourus en parallèle : chapitre « Arrays and strings » du cours.
