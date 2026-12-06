# Fiche — Deux pointeurs qui convergent

**1. À quoi ça sert, quand l'utiliser.** Chercher ou compter des paires dans une séquence triée (ou triable), sous une condition de somme, d'écart ou de comparaison. But : passer de O(n²) à O(n) en temps, en O(1) d'espace auxiliaire.

**2. Modèle mental.**
`i` au début, `j` à la fin : la fenêtre [i, j] contient tout ce qui n'est pas encore tranché. Une comparaison sur (i, j) tranche **un groupe entier** de paires, toutes celles d'une extrémité, puis cette extrémité sort de la fenêtre. Le tri garantit qu'aucune paire écartée n'était bonne.

**3. Gestes essentiels.**
- Énoncer la force brute et sa complexité, puis nommer la propriété qu'elle n'utilise pas (le tri).
- Raisonner sur les extrêmes : si `a[i] + a[j]` est trop grand, `a[j]` est trop grand avec tous les éléments restants, donc `j--`. S'il est trop petit, `a[i]` est trop petit avec tous, donc `i++`.
- Un seul mouvement par tour, puis on compare de nouveau.
- Boucle `while (i < j)` : une paire demande deux indices distincts.
- Écrire le squelette avant le code : condition de boucle, branches, un mouvement par branche.
- Justifier la complexité par l'écart `j − i`, qui part de n − 1 et diminue de 1 à chaque tour.
- Prouver par un invariant : pour une recherche, « la solution reste dans [i, j] » ; pour un comptage, « le compteur contient les paires valides ayant un indice hors de [i, j] ».
- Pour une recherche, renvoyer dans la branche trouvée et signaler l'absence après la boucle.

**4. Pièges et symptômes.**
| Piège | Symptôme |
|---|---|
| Déplacer un pointeur en boucle jusqu'à la cible | Une paire valide est sautée au milieu de la descente |
| `i <= j` au lieu de `i < j` | Un élément apparié avec lui-même |
| `>` au lieu de `≥` (ou l'inverse) avec des doublons | Paires comptées en trop ou en moins |
| Compter 1 paire au lieu de `j − i` | Résultat de comptage trop faible |
| `break` puis `return` des indices courants | Indices faux renvoyés sans erreur quand il n'y a pas de solution |
| Oublier un décalage d'indices demandé (à partir de 1) | Réponse décalée d'un rang |
| Somme de deux `int` sans regarder les bornes | Dépassement de capacité |
| Invariant « toujours vrai » (la somme est < k ou ≥ k) | Preuve qui ne dit rien du résultat |

**5. Comment vérifier.** Dérouler à la main un tableau de 2 éléments, un tableau avec doublons, une solution aux deux bords et une au milieu. Énoncer l'invariant et vérifier initialisation, conservation, terminaison. Nommer la quantité qui diminue à chaque tour.

**6. Sources.** Cormen et al., *Algorithmique* (Dunod, 3e éd.), §2.1 (invariants de boucle) ; LeetCode, *Interview Crash Course*, « Arrays and strings ». Détails dans `notes.md`.
