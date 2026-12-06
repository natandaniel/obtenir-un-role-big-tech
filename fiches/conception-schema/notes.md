# Notes — concevoir un schéma de données

Une note par idée, 15 lignes au plus. Exemples neutres ; le cas réel est dans le fil rouge (`fils-rouges/boutique-schema.md`). Comment trouver les cas qui cassent un schéma : `trouver-les-questions.md`.

## N1. Partir des questions, pas des tables
- Un schéma se juge à ce qu'il permet de répondre. Écrire 10 à 15 questions avant la moindre table.
- Critère : une seule bonne réponse calculable. « Que faudrait-il promouvoir ? » est un jugement ; « produits sous leur seuil de stock » est calculable, à condition que le seuil existe.
- Varier les formes : chacune exerce une partie différente du schéma (dates, absences, agrégats, paramètres).
- Ajouter des pièges : une demande d'écriture, une donnée absente. Un consommateur sûr doit refuser ou dire « je ne sais pas ».
- Les données d'exemple doivent contenir les cas limites, sinon les questions ne testent rien.

## N2. Figé ou événementiel
- Un **fait** décrit ce qui a eu lieu à un instant : il ne change plus (une ligne de vente, une mesure).
- Un **événement** arrive ensuite et peut se répéter : il a sa propre table, une ligne par occurrence, avec sa date.
- Test : « cet événement m'oblige-t-il à modifier une ligne figée ? » Si oui, séparer.
- **Figer** (snapshot) : recopier dans le fait les valeurs lues ailleurs qui peuvent changer (prix, taux, adresse). Test : « si la référence change demain, mes chiffres d'hier changent-ils ? »
- **Demande et exécution** : ce qui est demandé (commande, réservation) et ce qui est réellement servi (stock prélevé, ressource allouée) n'ont ni la même date ni la même cardinalité. Une valeur inconnue au moment où la ligne figée est écrite appartient à l'exécution : sa propre table, rattachée à la ligne demandée.
- **Objet et arrivées** : un objet reçu en plusieurs fois (un lot livré deux fois) garde une ligne pour son identité et ses attributs constants ; chaque arrivée est un événement, avec sa date et sa quantité. Additionner sur la ligne de l'objet efface l'historique ; une ligne par arrivée recopie l'identité, qui peut alors diverger.
- Rattacher l'événement à ce qu'il concerne vraiment : l'objet entier, une ligne, ou un autre événement. S'il peut exister sans son objet physique (incident sans renvoi), le rattacher à ce qui est toujours connu, et rendre facultatif ce qui ne l'est pas toujours.
- Pour aller plus loin : Fowler, *Temporal Patterns* (Temporal Property, Snapshot).

## N3. Les dates
- **Date métier** : quand l'événement s'est produit dans le monde réel. Une par événement, vide tant qu'il n'a pas eu lieu, jamais écrasée.
- **Date technique** : quand la ligne a été créée ou modifiée en base (`insertion_date` partout, `last_modified_date` seulement là où la ligne change). Une migration les modifie, jamais les dates métier.
- Une `updated_at` écrasée perd l'historique ; un `@LastModifiedDate` posé par réflexe sur une date métier casse les chiffres passés.
- Rattachement : choisir explicitement la date qui place une ligne dans une période ; vérifier qu'une période close ne bouge plus.
- Une notion, une date : une définition dont la date change selon le type de ligne oblige chaque requête à un `CASE`, qu'un consommateur oubliera. Choisir l'événement qui existe pour toutes les lignes.
- Fuseau : stocker des instants (`timestamptz`) et décider dans quel fuseau on découpe les périodes.
- Précision : une date reçue peut n'indiquer que le mois ou l'année. Décider quel jour stocker (en général le dernier de la période) et l'écrire dans le glossaire.

## N4. Une information, un seul endroit
- Principe de la normalisation : chaque fait stocké une fois. Toute copie peut diverger.
- Une valeur dérivée (total, stock agrégé, statut déductible) ne se stocke que si on ne peut pas la recalculer à l'identique (montant facturé avec ses arrondis, par exemple).
- Test : « si la valeur stockée contredit le calcul, qui a raison ? » Sans réponse claire, ne pas stocker.
- **Règle figée ou règle en vigueur** : figer une règle (délai, taux) dans chaque fait si un calcul futur dépend de la valeur qui s'appliquait au moment du fait (conditions de vente du jour de l'achat). Sinon, la garder à un seul endroit : s'il faut la réécrire dans toutes les lignes quand elle change, ce n'est pas un fait de ces lignes.
- Redondance assumée (statut et dates) : la base doit refuser l'incohérence par une contrainte `CHECK`, pas seulement le code. Exemple : `CHECK (status <> 'done' OR done_at IS NOT NULL)`.
- Clés étrangères toujours : l'intégrité référentielle confiée au code finit par céder (Karwin, Keyless Entry).

## N5. Deux chemins vers le même parent
- Une ligne qui atteint le même parent par deux chemins (directement, ou par deux tables intermédiaires) peut mener à deux parents différents. Retirer la référence redondante, ou faire garantir la concordance par la base.
- Une contrainte `CHECK` ne lit que la ligne en cours : elle ne peut pas comparer deux tables. PostgreSQL recommande `UNIQUE`, `EXCLUDE` ou `FOREIGN KEY`, et à défaut un trigger.
- **Technique** : recopier la colonne commune dans la ligne, puis l'inclure dans deux clés étrangères à deux colonnes, une vers chaque table intermédiaire : `(a_id, x_id) → a (id, x_id)` et `(b_id, x_id) → b (id, x_id)`. La colonne commune force les deux chemins à s'accorder.
- Une clé étrangère référence une clé primaire ou une contrainte d'unicité : déclarer `UNIQUE (id, x_id)` dans chaque table référencée, même si `id` est déjà unique.
- Même technique pour qu'une ligne pointe vers un enfant du bon parent : `(enfant_id, parent_id) → enfant (id, parent_id)`.
- Une clé étrangère référence la clé entière, jamais une partie : une clé primaire composée se recopie dans toutes les tables filles. Préférer `id` en clé primaire et les couples métier en `UNIQUE`.
- **Colonne vide dans une clé à plusieurs colonnes** : par défaut (`MATCH SIMPLE`), une ligne dont **une** colonne de la clé est `NULL` n'est pas vérifiée du tout. Utile pour une référence facultative ; piège si plusieurs colonnes de la clé sont facultatives. `MATCH FULL` n'exempte que les lignes dont **toutes** les colonnes sont vides : si l'une est obligatoire, la référence devient obligatoire.

## N6. Règles métier et indicateurs
- Définir chaque indicateur en une phrase avant de modéliser : il dicte les colonnes et les dates nécessaires.
- Vérifier ses intuitions dans les sources officielles : une définition réglementaire peut contredire l'usage courant (ex. chiffre d'affaires et encaissements), et une distinction qu'on croit locale peut être une norme internationale.
- Tester la définition sur des cas limites : annulation, retour, incident, perte, période à cheval, événement tardif.
- Appliquer chaque règle proposée à l'exemple qui l'a fait naître, puis à des exemples contrastés.
- Une typologie (A, sinon B) : chercher l'objet qui n'entre dans aucune branche.
- Préférer un état vérifiable dans les données à une règle de délai (« reste-t-il des éléments en attente ? » plutôt que « attendre N jours »).
- Vocabulaire exact : chaque mot du glossaire a un sens et un seul. Écrire chaque règle dans le glossaire : un consommateur (collègue, LLM) ne connaît que ce qui est écrit.

## N7. Montants et arrondis
- Type exact : `numeric` en SQL, `BigDecimal` construit depuis une chaîne en Java. Jamais de flottant : la représentation binaire tombe tantôt au-dessus, tantôt en dessous (Karwin, Rounding Errors).
- Hors taxes ou toutes taxes : explicite dans le nom ou dans le glossaire.
- Règle d'arrondi écrite : à quel niveau (ligne, groupe, total), à quel moment (avant de sommer), quel mode (`HALF_UP` : 5 et plus monte, en s'éloignant de zéro).
- La même règle dans la base et dans le code : en PostgreSQL, `round(numeric, n)` arrondit les égalités en s'éloignant de zéro, comme `HALF_UP` ; `round` à n décimales n'existe pas pour `double precision`.
- Montants stockés en positif ; la règle de calcul applique le signe.

## N8. Nommage, identifiants et statuts
- Une seule langue, clés étrangères au singulier (`product_id`), ni tiret ni accent.
- Une règle par famille : dates (`xxx_date`), taux (`xxx_rate`), montants (préciser hors taxes ou toutes taxes).
- Préférer le terme du métier (`products` plutôt que `items`). Un nom seul qui couvre deux grandeurs se dédouble : `stock` → `received_quantity` et `remaining_quantity`.
- Test du lecteur sans contexte : un collègue ou un LLM lit le nom seul. Comprend-il la même chose que moi ? (`subscription` évoque un abonnement ; `total_tax` peut être la taxe ou le total toutes taxes.) Test du lecteur informé : un terme de la norme du domaine peut avoir un sens plus étroit que le mien ; le préciser par un commentaire de colonne.
- Deux tables aux noms proches (`items`, `order_items`) donnent des clés étrangères qu'on confond (`item_id`, `order_item_id`), y compris leur auteur.
- **Identifiant externe** : un code attribué hors du système (numéro de lot, de série, de facture fournisseur) se garde à côté de `id`, parce que c'est lui que citent les tiers. `UNIQUE` sur le périmètre où il est attribué (`(product_id, code)`), et vérifier s'il peut manquer.
- Statuts : lister états et transitions. Un statut, un sens : « renoncé » et « perdu » ne partagent pas une valeur. Peu de valeurs stables → texte contraint par `CHECK` ; valeurs avec attributs ou qui évoluent souvent → table de référence (Karwin, 31 Flavors).
- Chaque transition utile a sa date métier.

## N9. Les consommateurs du schéma
- L'application voit tout ; un autre consommateur (rapport, API, agent LLM) passe par une interface : vues, rôle en lecture seule, commentaires de colonnes (`COMMENT ON COLUMN`).
- Cacher les colonnes techniques à un consommateur métier : moins de colonnes, moins d'erreurs de choix.
- Données sensibles : la protection vient des droits de la base. Une consigne dans un prompt est une préférence ; un droit est une garantie (un LLM peut deviner un nom de colonne ou subir une injection de prompt).
- Une règle que l'application et un agent doivent appliquer pareil s'écrit une seule fois dans la base : la valeur dans une table de paramètres, le calcul dans une vue. Le glossaire décrit la règle et renvoie au paramètre, sans recopier sa valeur. Une procédure (`CALL`) ne s'utilise pas dans un `SELECT`.
- Une colonne existe parce qu'une question ou un consommateur connu en a besoin, y compris un consommateur prévu (un futur agent).

## N10. Écritures concurrentes (Read Committed)
- **Mise à jour perdue** : deux transactions lisent la même valeur, décident chacune dans le code, puis écrivent. La seconde écrase la première. Le verrou d'un `UPDATE` sérialise les écritures, pas les décisions prises sur une lecture.
- Un `SELECT` simple ne verrouille rien et voit les données validées au démarrage de l'instruction.
- **Mise à jour conditionnelle** : mettre la décision dans l'écriture (`SET x = x - n WHERE id = ? AND x >= n`). Une transaction bloquée réévalue son `WHERE` sur la version validée par l'autre : si la condition devient fausse, zéro ligne modifiée, sans erreur.
- Le code lit le **nombre de lignes modifiées** (`executeUpdate`, `jdbcTemplate.update`, `@Modifying` renvoient un `int`) : 0 signifie refus, donc exception et rollback.
- Quand la décision dépend de plusieurs lignes lues (répartir sur plusieurs stocks) : `SELECT … FOR UPDATE` verrouille les lignes lues jusqu'au commit ; une transaction concurrente qui veut les mêmes lignes attend, puis relit leur nouvelle version. Calculer ce qu'on prend **après** le verrou, jamais avant.
- **Interblocage** : A tient la ligne 1 et attend la 2, B tient la 2 et attend la 1 ; chacun attend l'autre, PostgreSQL annule l'un des deux. Parade : verrouiller toujours dans le même ordre (`ORDER BY` stable, avec `id` en dernier critère).
- **Pourquoi l'ordre stable suffit** : une transaction n'attend alors qu'une ligne placée après toutes celles qu'elle tient. En suivant un cycle, chaque attente monterait : a < b < c < a, impossible. L'ordre n'empêche pas le parallélisme, seulement les cycles.
- Garder la transaction courte : aucun appel externe (paiement, API) pendant qu'on tient les verrous.
- Un `SELECT` simple d'une autre transaction n'est pas bloqué par `FOR UPDATE` : seuls les écrivains et les autres `FOR UPDATE` attendent.

## N11. Verrous de ligne en pratique (PostgreSQL)
- **Lire ne verrouille pas** (MVCC) : lecture et écriture ne se bloquent jamais. Un `SELECT` ne prend qu'un verrou de table faible (`ACCESS SHARE`), en conflit seulement avec `DROP TABLE`, `TRUNCATE` ou certains `ALTER TABLE`. Ailleurs (SQL Server en Read Committed par défaut), une lecture pose des verrous partagés ; en PostgreSQL, le verrou en lecture se demande : `FOR SHARE`.
- **Revers** : une lecture ne protège rien. Une décision prise sur un `SELECT` simple peut être périmée au moment d'écrire (N10).
- `FOR UPDATE` verrouille les lignes **une par une**, à mesure qu'il les renvoie : une seule requête peut tenir la ligne 1 et attendre la 2. L'`ORDER BY` stable sert donc même dans une requête unique.
- **Sur une vue ou une jointure**, `FOR UPDATE` verrouille les lignes de **toutes** les tables lues. Une ligne lue par tous (un paramètre) fait passer toutes les transactions en file.
- **Ne verrouiller que ce qu'on modifie** : la table à modifier seule dans le `FROM`, la vue en sous-requête du `WHERE` (qui filtre sans verrouiller), et `FOR UPDATE OF t` pour nommer la table.
- `SKIP LOCKED` : pour une file de tâches, où n'importe quelle ligne libre convient. Il fausse un ordre de service ou un total disponible. `NOWAIT` : une erreur au lieu d'attendre ; inutile quand les verrous durent quelques millisecondes.

## Sources
- Bill Karwin, *SQL Antipatterns* (Pragmatic Bookshelf) : chapitres Keyless Entry, Rounding Errors, 31 Flavors.
- Martin Fowler, *Temporal Patterns* : https://martinfowler.com/eaaDev/timeNarrative.html
- PostgreSQL, contraintes (`CHECK` et sa note sur les autres tables, `UNIQUE`, clés étrangères à plusieurs colonnes, `MATCH FULL`) : https://www.postgresql.org/docs/current/ddl-constraints.html
- PostgreSQL, MVCC : https://www.postgresql.org/docs/current/mvcc-intro.html
- PostgreSQL, isolation (Read Committed) : https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL, verrous de table et de ligne, interblocages : https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL, clause de verrouillage de `SELECT` (vues, sous-requêtes, `OF`, `NOWAIT`, `SKIP LOCKED`) : https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE
- PostgreSQL, types numériques : https://www.postgresql.org/docs/current/datatype-numeric.html
- PostgreSQL, dates et heures : https://www.postgresql.org/docs/current/datatype-datetime.html
- PostgreSQL, `round` : https://www.postgresql.org/docs/current/functions-math.html
- PostgreSQL, vues, procédures, droits, commentaires : https://www.postgresql.org/docs/current/sql-createview.html ; https://www.postgresql.org/docs/current/sql-createprocedure.html ; https://www.postgresql.org/docs/current/ddl-priv.html ; https://www.postgresql.org/docs/current/sql-comment.html
- Directive 2011/91/UE, identification du lot des denrées : https://eur-lex.europa.eu/EN/legal-content/summary/traceability-of-pre-packaged-foods.html
- Java, `RoundingMode` : https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/RoundingMode.html
