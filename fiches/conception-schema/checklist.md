# Pense-bête — les questions à se poser, dans l'ordre

À dérouler à chaque conception ou évolution de schéma. Le pourquoi de chaque étape est dans `notes.md`. Pour trouver les cas qui mettent chaque réponse en défaut : `trouver-les-questions.md`.

## 1. Les questions
- Quelles questions le schéma doit-il permettre de répondre : pilotage, opérations, consommateurs futurs (API, agents, rapports) ?
- Chacune a-t-elle une seule bonne réponse calculable ? Sinon : la rendre calculable par une règle écrite, ou la retirer si elle relève du jugement.
- Les formes de requête sont-elles variées : agrégat par période, top N, absence (« jamais »), taux, comparaison entre périodes, première occurrence, paramètre ?
- Y a-t-il des questions pièges : demande d'écriture, donnée absente ?
- Les données d'exemple déclenchent-elles chaque cas, y compris les cas limites ?

## 2. Entités et cardinalités
- Ai-je écrit à la main les lignes d'un cas concret ?
- Pour chaque relation : le cas aucun, un seul, plusieurs ?
- Une relation plusieurs-à-plusieurs porte-t-elle des attributs ? Il lui faut sa table.
- Le domaine impose-t-il une structure particulière (lots, versions, hiérarchie) ? S'applique-t-elle à tous les objets, ou certains y échappent-ils ?

## 3. Figé ou événementiel
- Cette donnée décrit-elle ce qui a eu lieu (figé) ou ce qui arrive ensuite (événement) ?
- Chaque valeur de la ligne est-elle connue au moment où la ligne est écrite ? Sinon, séparer la demande (figée quand elle est faite) de son exécution (écrite plus tard).
- Un événement oblige-t-il à modifier une ligne figée ? Alors il lui faut sa table.
- Une valeur lue ailleurs peut-elle changer demain ? Alors la figer dans le fait.
- L'événement peut-il se répéter ? Une ligne par occurrence.
- À quoi l'événement appartient-il : à l'objet entier, à une ligne, à un autre événement ?
- Un événement peut-il exister sans son objet physique (incident signalé sans renvoi) ? Ses colonnes facultatives le permettent-elles ?

## 4. Les dates
- Quels événements du cycle de vie dois-je pouvoir dater ?
- Chaque date est-elle renseignée une fois, jamais écrasée ?
- Dates métier et dates techniques sont-elles séparées ?
- Quelle date rattache une ligne à une période ? Une période close peut-elle encore bouger ?
- Chaque notion a-t-elle une seule date, la même pour toutes les lignes, sans dépendre d'un type ?
- Quel fuseau horaire ? Dans quelle période tombe un événement à 23 h 30 le dernier jour ?
- Quelle est la précision de la date reçue (jour, mois, année seule) ? Quel jour stocker ?

## 5. Une information, un seul endroit
- Cette colonne se recalcule-t-elle à partir d'autres ? Pourquoi la stocker ?
- Si la valeur stockée contredit le calcul, qui a raison ?
- Une règle (délai, marge, taux) : un calcul futur dépend-il de la valeur en vigueur au moment du fait ? Oui → la figer dans le fait. Non → un seul endroit, la règle en vigueur.
- Si cette règle change demain, combien d'endroits faut-il modifier ?
- Une ligne atteint-elle le même parent par deux chemins, ou porte-t-elle deux références redondantes ? La base garantit-elle qu'ils concordent ?
- Redondance assumée : la base empêche-t-elle les incohérences ?

## 6. Règles métier et indicateurs
- Chaque indicateur est-il défini en une phrase, vérifié dans une source officielle, testé sur des cas limites ?
- Chaque règle proposée a-t-elle été appliquée à l'exemple qui l'a fait naître ?
- Une règle ou un type à plusieurs branches : un objet n'entre-t-il dans aucune ?
- Un état vérifiable dans les données remplace-t-il les règles de délai ?
- Le vocabulaire est-il exact ?
- Chaque règle est-elle écrite dans le glossaire ?

## 7. Statuts et cycle de vie
- Quels états, quelles transitions permises ?
- Un même statut aurait-il deux sens (renoncé par le client, perdu par le transporteur) ? Alors deux statuts.
- Table de référence (valeurs avec attributs, qui évoluent) ou texte contraint (peu de valeurs stables) ?
- Chaque transition utile a-t-elle sa date, et la base garantit-elle la cohérence statut / dates ?

## 8. Montants
- Type exact (`numeric`), jamais flottant ?
- Hors taxes ou toutes taxes : explicite ?
- Règle d'arrondi écrite : où, quand, quel mode ? La même dans la base et dans le code ?
- Signe : montants stockés en positif, signe appliqué par la règle ?

## 9. Nommage
- Une seule langue, singulier pour les clés étrangères, ni tiret ni accent ?
- Une règle par famille de colonnes (dates, montants, taux) ?
- Que comprend un lecteur sans contexte de chaque nom ? Et un lecteur qui connaît la norme du domaine ?

## 10. Consommateurs
- Qui lit la base, et que doit voir chacun ?
- Les données sensibles sont-elles protégées par les droits de la base ?
- Chaque colonne répond-elle à une question ou à un consommateur connu ?
- Une règle que l'application et un agent doivent appliquer pareil est-elle écrite une seule fois dans la base (paramètre, vue) ?

## 11. Itérer
- Ai-je rejoué toutes les questions et tous les cas sur cette version ?
- Résolus, ouverts, régressions : une correction a-t-elle défait un acquis ?
- Chaque colonne a-t-elle, notée à côté d'elle, la question qui l'a fait naître ?
