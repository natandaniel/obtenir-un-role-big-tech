# Lacunes : bases de données

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

Acquises sur le tas, en mission : je fais ce qu'il faut sur le moment, sans recul ni réflexes de conception.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Fonctionnement des verrous : je croyais qu'un `SELECT` verrouille, et que `FOR UPDATE` pose tous ses verrous d'un coup | Boutique, 29 nov. | Notes N10 et N11, cartes Anki |
| Encore le 6 déc. : une vue crue verrouillée (« file FIFO pour accéder à la vue »), un `SELECT` simple cru bloqué par un verrou de ligne. En réalité une vue ne verrouille rien, et un lecteur ne attend jamais un écrivain (MVCC) ; le verrou porte sur la ligne entière, pas sur une colonne (ça, vu juste) | Boutique, 6 déc. | Cartes Anki ; note à ajouter dans `conception-schema/notes.md` |
| Lignes fantômes : `FOR UPDATE` ne verrouille que les lignes qui existent ; une ligne insérée par une autre transaction lui échappe. Scénario déroulé juste, mais la raison donnée d'abord pour stocker un compteur était la performance, pas la justesse | Boutique, 6 déc. | Carte Anki ; réflexe : dérouler deux transactions simultanées sur le dernier article |
| Valeur qui dépend du temps stockée : compteur de « stock vendable » proposé, que rien ne corrige quand un lot franchit sa limite à minuit | Boutique, 6 déc. | Réflexe : pour toute valeur stockée, demander si le temps la fait changer |
| Règle de vente jugée à l'achat plutôt qu'à la livraison ; vendre un produit à DLC livré après sa date jugé « pas idéal » et renvoyé à la gestion des stocks, alors que c'est interdit (R. 412-9) et que le système aurait accepté une vente impossible à honorer | Boutique, 6 déc. | Réflexe : confronter une règle à la date où le client reçoit, et au droit |
| Prouver une propriété en général plutôt que sur un exemple (l'ordre stable contre l'interblocage) | Boutique, 29 nov. | Note N10 ; exiger la preuve générale en séance |
| Effet d'un verrou sur une vue ou une jointure | Boutique, 29 nov. | Note N11 |
| Objet ou événement : j'ai d'abord additionné les réceptions sur la ligne du lot | Boutique, 29 nov. | Note N2 |
| Contraintes entre tables (clés étrangères à plusieurs colonnes, `MATCH SIMPLE`) | Boutique, 22-27 nov. | Note N5 |
| Les questions à se poser pour concevoir un schéma (deux chemins, une notion une date, qui attribue un identifiant) | Boutique, depuis le 21 nov. | Pense-bête et `trouver-les-questions.md` |
| Nommer une table : nom tiré de ce que contient la commande (`order_selected_batches`, `order_reimbursements`) plutôt que de ce que représente une ligne et de l'événement qui la crée | Boutique, 6 déc. | Règle de nommage écrite dans le schéma |
| SQL et PostgreSQL de base : pas une maîtrise complète | Déclaré le 29 nov. | Écrire à la main les requêtes des 13 questions de test de la boutique, d'ici le 31 décembre |
| Noms des tables et colonnes de la boutique oubliés une semaine après (kata HTTP du 4 déc.) | Kata HTTP, 4 déc. | Relire `boutique-schema.md` avant chaque kata HTTP du vendredi |
| Piège de `NOT IN` inconnu : un seul `NULL` dans la sous-requête et plus aucune ligne ; réflexe `NOT EXISTS` | Agent analyste, 5 déc. | Carte Anki ; à appliquer dans les 13 requêtes écrites à la main |
| `IN (sous-requête)` appelé « jointure » : c'est une semi-jointure (filtre sans ajouter de colonnes) | Agent analyste, 5 déc. | Carte Anki |
| Un même filtre (`delivered`) pour deux notions : « catégories habituelles » et « déjà acheté » (une commande en cours compte comme achat) | Agent analyste, 5 déc. | Réflexe : un filtre par notion, justifié séparément |
| `current_date` suit le fuseau de la session (`TimeZone`), pas celui de l'utilisateur ; fuseau réglable avec `SET TIME ZONE` ou `ALTER ROLE … SET timezone` | Agent analyste, 5 déc. | Carte Anki |

## Ce qui marche
- Boutique (6 déc.) : réservation au niveau du produit à l'achat et choix des lots à la préparation proposés seul (conception standard) ; scénario des lignes fantômes déroulé juste ; annulation trouvée comme troisième événement du compteur ; idée d'une règle en base (trigger) proposée seul ; compteur placé hors de `products` et justifié par ce que bloque chaque verrou ; casse et écart d'inventaire trouvés ; `remaining_quantity` justifiée seul par la simplicité de la vue et le coût de maintenance.
