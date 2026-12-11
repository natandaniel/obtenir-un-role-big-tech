# Lacunes : mesure et preuve

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Conclusion plus forte que les données : « c'est SQS, pas le scaling » sur un seul gros lot à 2 pods ; « proportionnel au volume » contredit par les lots moyens | LinkedIn, 3 déc. | Formuler ce que la mesure isole vraiment (la refonte, pas la technologie) ; chercher le chiffre qui contredit avant de conclure |
| Souvenirs chiffrés invérifiables (150 Go de RAM, aucune interruption chez SFR) | LinkedIn, 3 déc. | Règle : un chiffre écrit = une requête ou un mécanisme que je sais expliquer |

## Ce qui marche
- Mesure de la refonte SQS (3 déc.) : lots en échec exclus, comparaison à taille égale, nature des lots vérifiée, exports lancés seuls isolés pour écarter l'attente ; retire seul la V1 et les chiffres dont il doute.
