# Fiche — Concevoir un schéma de données

**1. À quoi ça sert, quand l'utiliser.** Avant de créer ou de faire évoluer un schéma relationnel. But : un schéma qui répond sans ambiguïté aux questions prévues, dont le passé ne bouge plus, et qu'un humain ou un LLM lit sans se tromper.

**2. Modèle mental.**
Questions → entités et cardinalités → figé ou événementiel → dates → une seule source de vérité → règles écrites (glossaire) → une interface par consommateur. À chaque étape : « dans quel cas est-ce faux ? »

**3. Gestes essentiels.**
- Écrire d'abord les questions ; chacune doit avoir une seule réponse calculable.
- Écrire à la main les lignes d'un cas concret avant de valider une table.
- Figer dans le fait les valeurs qui changent ailleurs ; un événement = une ligne + une date.
- Pour chaque valeur d'une ligne figée : est-elle connue au moment où la ligne est écrite ? Sinon, séparer la demande de son exécution.
- Une règle (délai, marge, taux) : la figer dans le fait si un calcul futur dépend de sa valeur passée ; sinon, un seul endroit lu par tous (paramètre en base, calcul dans une vue).
- Une date métier par événement, jamais écrasée ; les dates techniques à part. Une notion, une date, pour toutes les lignes.
- Ne stocker un calcul que s'il ne se recalcule pas à l'identique.
- Définir chaque indicateur (source officielle, cas limites) avant de modéliser.
- Faire garantir la cohérence par la base : clés étrangères, `CHECK`, types stricts. Entre deux tables, `CHECK` ne suffit pas : clés étrangères à plusieurs colonnes partageant la colonne commune.
- Exposer aux consommateurs une interface (vues, rôle) plutôt que les tables.
- Éprouver chaque table et chaque règle par les familles de questions (`trouver-les-questions.md`).

**4. Pièges et symptômes.**
| Piège | Symptôme |
|---|---|
| Valeur de référence lue au lieu d'être figée | L'historique change quand la référence change |
| Demande et exécution dans la même ligne | Une ligne figée à modifier quand l'exécution diffère de la demande |
| Règle en vigueur recopiée dans chaque ligne, ou en dur dans le code et le prompt | À réécrire partout quand elle change ; l'application et l'agent divergent |
| Date écrasée (`updated_at`, `@LastModifiedDate`) | Une période close change après coup |
| Date choisie selon le type de ligne | Un consommateur oublie le `CASE` et se trompe de période |
| Même information à deux endroits | Deux réponses à la même question |
| Même parent atteint par deux chemins | Les deux chemins mènent à deux parents différents |
| Règle de délai au lieu d'un état vérifiable | Chiffre faux quand le délai ne suffit pas |
| Flottant pour l'argent | Arrondis imprévisibles |
| Cohérence confiée au seul code | Lignes orphelines ou incohérentes après un script ou un bug |
| Nom ambigu | Mauvaise colonne choisie par un collègue ou un LLM |
| Protection par le prompt | Données sensibles lues malgré la consigne |

**5. Comment vérifier.** Rejouer toutes les questions et tous les cas à chaque version. Une période close peut-elle encore bouger ? Si la valeur stockée contredit le calcul, qui a raison ? Si la règle change demain, combien d'endroits faut-il modifier ? Que comprend un lecteur sans contexte de ce nom ? Insérer une ligne incohérente : la base la refuse-t-elle ? Chaque entité est-elle passée à la grille des familles de questions ?

**6. Sources.** Karwin, *SQL Antipatterns* (Keyless Entry, Rounding Errors, 31 Flavors) ; Fowler, *Temporal Patterns* ; documentation PostgreSQL (contraintes, types numériques et dates, vues, droits, commentaires) ; Javadoc `RoundingMode`. Liens dans `notes.md`.
