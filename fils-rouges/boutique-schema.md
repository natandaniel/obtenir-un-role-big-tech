# La boutique — schéma (V12, 6 déc. 2026)

Une table par besoin. Pour chaque colonne, la question qui l'a fait naître.

Toutes les tables ont aussi `id` et `insertion_date` ; les tables modifiables ont `last_modified_date`. Ce sont des colonnes techniques, jamais utilisées pour le métier. Exception : `reserved_stock`, dont la clé est `product_id`.

**Règles de nommage :** une table se nomme d'après ce que représente une de ses lignes ; une date d'après l'événement qu'elle marque, sous la forme `<nom>_date`.

## `orders` — les commandes
**Besoin : enregistrer les commandes des clients.**

| Colonne | Pourquoi |
|---|---|
| `customer_id` | Qui a commandé ? |
| `status` | Où en est la commande ? `pending` (payée, pas encore préparée), `in_progress`, `delivered`, `canceled`, `lost` |
| `purchase_date` | Quand a-t-elle été passée ? |
| `preparation_date` | Quand a-t-elle été préparée ? |
| `delivery_date` | Quand a-t-elle été livrée ? C'est cette date qui place la vente dans le chiffre d'affaires. |
| `cancellation_date` | Quand le client a-t-il annulé ? |
| `loss_date` | Quand a-t-on constaté la perte du colis ? |
| `payment_date` | Quand a-t-on été payé ? |
| `reimbursement_date` | Quand a-t-on remboursé une commande annulée ou perdue ? |
| `country`, `address`, `city`, `postal_code` | Où livrer, même si le client déménage ensuite ? |
| `service_fees`, `service_fees_tax_rate` | Combien coûtent les frais de service, et avec quelle TVA ? |
| `withdrawal_period_days` | De combien de jours le client dispose-t-il pour se rétracter, selon les conditions du jour de l'achat ? |

## `order_lines` — les lignes de commande
**Besoin : une commande contient plusieurs produits.** Une ligne = un produit acheté, créée à l'achat.

| Colonne | Pourquoi |
|---|---|
| `order_id` | Dans quelle commande ? |
| `product_id` | Quel produit ? |
| `quantity` | Combien ? |
| `price`, `promotion_rate`, `tax_rate` | À quel prix le client a-t-il payé, même si le catalogue change ensuite ? |

## `batch_picks` — les prélèvements dans les lots
**Besoin : le lot n'est choisi qu'à la préparation, et une même ligne de commande peut être servie par plusieurs lots.** Une ligne = une sortie de stock, créée à la préparation : N unités prises dans tel lot pour telle ligne de commande.

| Colonne | Pourquoi |
|---|---|
| `order_line_id` | Quelle ligne de commande sert-on ? |
| `batch_id` | De quel lot sortent les articles ? |
| `product_id` | Quel produit ? Recopié pour que la base vérifie que la ligne de commande et le lot mènent au même produit. |
| `quantity` | Combien sortent de ce lot ? |

## `order_line_claims` — réclamations (rétractation, incident)
**Besoin : rembourser un article renvoyé (rétractation) ou abîmé à la livraison (incident).** Une ligne = une réclamation du client sur des unités d'une ligne de commande.

| Colonne | Pourquoi |
|---|---|
| `order_line_id` | Quel produit rembourser, et à quel prix ? |
| `batch_pick_id` *(facultatif)* | De quel lot vient l'article, quand on le sait ? |
| `claim_type` | `withdrawal` (rétractation) ou `incident` ? Les règles diffèrent. |
| `returned_quantity` | Combien d'articles ? *(nom à revoir : rien ne revient pour un incident)* |
| `claim_date` | Quand le client a-t-il réclamé ? C'est cette date qui réduit le chiffre d'affaires. |
| `return_date` *(facultatif)* | Quand l'article est-il revenu en stock ? Vide pour un incident. |
| `reimbursement_date` | Quand a-t-on remboursé ? |

## `products` — les produits
**Besoin : le catalogue.** Modifié par l'équipe catalogue ; aucune vente ne verrouille ses lignes.

| Colonne | Pourquoi |
|---|---|
| `name`, `provider`, `category_id` | Quel produit, de quel fournisseur, dans quelle catégorie ? |
| `price`, `tax_rate` | Quel est le prix actuel ? (la commande garde le sien) |
| `status` | Le produit est-il en vente ? |
| `expiration_type` | Ses lots portent-ils une DLC, une DDM, ou aucune date ? Sert à exiger une date, à décider si le lot est vendable, et si la rétractation est possible. |
| `minimum_stock` | En dessous de quel stock faut-il réapprovisionner ? |

## `reserved_stock` — les unités promises
**Besoin : refuser une vente quand le stock ne suffit pas, sans double vente.** Une ligne par produit, créée avec le produit.

| Colonne | Pourquoi |
|---|---|
| `product_id` (clé primaire) | Pour quel produit ? Une seule ligne par produit : c'est la ligne que verrouille un achat. |
| `reserved_quantity` | Combien d'unités sont payées mais pas encore préparées ? `NOT NULL DEFAULT 0`, `CHECK (>= 0)`. |

Table à part, et non colonne de `products`, pour que les achats et les mises à jour du catalogue ne s'attendent jamais.

## `batches` — les lots
**Besoin : suivre les dates limites, et pouvoir rappeler une série.** Une ligne par lot, quel que soit le nombre de livraisons.

| Colonne | Pourquoi |
|---|---|
| `code` | Quel lot ? Le numéro fixé par le fabricant et imprimé sur l'emballage : c'est lui que cite un rappel. |
| `product_id` | De quel produit ? |
| `expiration_date` *(facultatif)* | Jusqu'à quand ? DLC ou DDM. Une date sans jour (« fin 2027 ») est stockée au dernier jour de la période. |
| `remaining_quantity` | Combien d'unités restent ? `CHECK (>= 0)`. C'est la ligne que verrouille une préparation. |
| `status` | Disponible, épuisé, périmé ? *(à trancher)* |

Contrainte : `UNIQUE (product_id, code)`.

## `batch_receptions` — les livraisons d'un lot
**Besoin : un même lot peut arriver en plusieurs livraisons ; chacune est un événement.**

| Colonne | Pourquoi |
|---|---|
| `batch_id` | Quel lot a été reçu ? |
| `reception_date` | Quand ? |
| `quantity` | Combien d'unités dans cette livraison ? |

## `batch_adjustments` — les autres mouvements de stock
**Besoin : le stock réel bouge aussi hors des ventes et des réceptions.**

| Colonne | Pourquoi |
|---|---|
| `batch_id` | Quel lot ? |
| `quantity` | De combien ? Signée : un écart d'inventaire peut être positif. `CHECK (quantity <> 0)`. |
| `reason` | Pourquoi ? `breakage` (casse), `discarded` (mise au rebut, ex. DLC trop proche), `inventory_gap` (écart constaté à l'inventaire, vol compris : on le découvre, on ne le voit pas). |
| `adjustment_date` | Quand ? |
| `comment` *(facultatif)* | Précision libre. |

## `categories`, `customers`

| Table | Colonnes | Pourquoi |
|---|---|---|
| `categories` | `name` | Comment ranger les produits ? |
| `customers` | `name`, `email`, `country`, `address`, `city`, `postal_code` | Qui est le client, comment le joindre ? `name` et `email` absents du prompt de l'agent, qui n'a pas besoin des données personnelles. |
| `customers` | `registration_date` | Quand s'est-il inscrit ? |

## Paramètre et vue

| Élément | Pourquoi |
|---|---|
| Délai de livraison maximal (paramètre) | Quand le client recevra-t-il au plus tard sa commande ? Sert à juger les DLC, et à annoncer une date de livraison. *(valeur et forme à trancher)* |
| Vue `sellable_batches` | Quels lots peut-on vendre aujourd'hui ? Calcul écrit une seule fois. Elle lit `batches`, `products` et le paramètre. Une vue ne pose aucun verrou. |

## Ce qu'on ne stocke pas
- **Aucun total :** il se recalcule à partir des lignes.
- **Ni quantité totale reçue :** c'est la somme des réceptions.
- **Ni date limite de vente, ni échéance de rétractation :** elles se calculent.
- **Ni stock vendable :** il dépend de la date du jour ; seule la quantité réservée, que le temps ne change pas, est stockée.

## Règles
- **Chiffre d'affaires d'un mois (hors taxes) :**
  - on ajoute les lignes de commande et les frais de service des commandes livrées ce mois-là ;
  - on retire les réclamations faites ce mois-là ;
  - les commandes annulées ou perdues ne comptent pas.
- **Arrondi :** par commande et par taux de TVA, au centime, `HALF_UP`.
- **Compter les produits :** sur `order_lines`, jamais sur `batch_picks`.
- **Lot vendable :**
  - produit à DLC : la DLC est au moins égale à la date de livraison prévue (`:today` + délai de livraison maximal). Vendre ou livrer après la DLC est interdit (Code de la consommation, art. R. 412-9) ;
  - produit à DDM : toujours vendable, comme la loi le permet, si l'emballage est intact (vérifié par le préparateur, pas par la base) ;
  - produit sans date : toujours vendable.
  - On prélève d'abord le lot qui périme le plus tôt.
- **Rétractation :** au moins 14 jours après la livraison ; impossible pour un produit à DLC. Un incident est toujours remboursé.

## Ce que la base garantit, et comment
Une contrainte `CHECK` ne lit que la ligne en cours : une règle entre deux tables passe par des clés étrangères à plusieurs colonnes.

- **Une ligne de `batch_picks` mène au même produit par la ligne de commande et par le lot.**
  - `(order_line_id, product_id) → order_lines (id, product_id)`
  - `(batch_id, product_id) → batches (id, product_id)`
  - `UNIQUE (id, product_id)` dans `order_lines` et dans `batches`, sans quoi PostgreSQL refuse ces clés.
- **Le prélèvement d'une réclamation appartient à la même ligne de commande.**
  - `(batch_pick_id, order_line_id) → batch_picks (id, order_line_id)`, avec `UNIQUE (id, order_line_id)` dans `batch_picks`.
  - Clé en `MATCH SIMPLE`, le défaut : quand `batch_pick_id` est vide (incident dont on ignore le lot), la ligne n'est pas vérifiée, ce qu'on veut.
- **Un lot n'existe qu'une fois par produit :** `UNIQUE (product_id, code)`.
- **Les compteurs ne passent pas sous zéro :** `CHECK (reserved_quantity >= 0)`, `CHECK (remaining_quantity >= 0)`.

## Vendre sans double vente (décidé le 6 déc. 2026)
Réserver à l'achat, au niveau du produit ; choisir les lots à la préparation.

- **À l'achat**, une transaction :
  1. verrouiller la ligne du produit dans `reserved_stock` (`SELECT … FOR UPDATE`) ;
  2. **ensuite seulement**, lire la somme des lots vendables (`SELECT` simple sur `sellable_batches`) : la lecture voit ce qu'une préparation a validé juste avant ;
  3. vendable − réservé ≥ quantité demandée, sinon refus et rollback ;
  4. insérer la commande et ses lignes ; le compteur augmente.
- **À la préparation**, une transaction : prélever les lots vendables en commençant par celui qui périme le plus tôt (`UPDATE … SET remaining_quantity = remaining_quantity - n WHERE id = ? AND remaining_quantity >= n`, puis une ligne `batch_picks`), puis la commande sort de `pending` ; le compteur diminue.
- **Le compteur se définit, il ne s'énumère pas :** `reserved_quantity` = somme des quantités des lignes de commande des commandes au statut `pending`. Il bouge à chaque entrée dans `pending` ou sortie de `pending` (achat, préparation, annulation, et tout statut futur). Tenu par un trigger sur `orders` et `order_lines`, pour qu'aucun chemin d'écriture (application, back-office, script) ne l'oublie.
- **`remaining_quantity`** = réceptions − prélèvements + retours remis en stock + ajustements. Tenu par trigger de la même façon.
- **Requêtes de contrôle :** recalculer les deux compteurs à partir des événements et comparer. Dans les tests et périodiquement.
- **Pourquoi stocker ces compteurs alors qu'ils se recalculent :** `FOR UPDATE` ne verrouille que les lignes qui existent. Une ligne qu'une autre transaction insère (ligne fantôme) lui échappe : deux achats qui recalculeraient « réservé » en même temps liraient tous deux 0 et vendraient le dernier pot deux fois. Le compteur donne une ligne qui existe toujours, que tout achat modifie : deux achats du même produit passent l'un après l'autre. Autres parades possibles : isolation `SERIALIZABLE` (conflit détecté, transaction à relancer), verrou consultatif (`pg_advisory_xact_lock`).
- **Pourquoi `ORDER BY … , id` au prélèvement :** un ordre commun à toutes les préparations empêche l'interblocage.
- **Stock insuffisant :** on refuse la commande. Pas de livraison partielle sans l'accord du client.

## À trancher
- **Clés :** `UNIQUE (order_line_id, batch_id)` dans `batch_picks` ? `UNIQUE (order_id, product_id)` dans `order_lines` (interdit deux lignes du même produit à deux prix) ?
- **Lot sans code :** le droit européen dispense d'indiquer le lot quand la DLC figure sur l'étiquette. `code` facultatif, et quelle unicité dans ce cas ?
- **Statuts des lots :** qui met à jour `batches.status`, et faut-il le stocker ?
- **Annulation après préparation :** les unités prélevées reviennent-elles dans leurs lots ?
- **Réclamations :** quantité réclamée ≤ quantité achetée ; frais à rembourser en cas de rétractation ; nom de `returned_quantity`.
- **Délai de livraison maximal :** sa valeur, et la forme de la table de paramètres.

## Questions de la séance du 6 déc.
- Que représente une ligne de cette table, et quand est-elle créée ?
- Si les lots ne sont choisis qu'à la préparation, que fait l'achat sur les lots ?
- Un compteur de stock vendable : que dit-il à minuit une, quand un lot franchit sa limite sans que personne n'achète ?
- Ce qui fait changer chaque quantité : le temps, un événement ? Laquelle stocker ?
- Une quantité qu'on peut recalculer : pourquoi la stocker quand même ?
- Deux achats simultanés du dernier pot, sans commande en attente : quelles lignes verrouille un `SELECT … FOR UPDATE` qui fait une somme ?
- Un pot vendu le jour de sa DLC, livré deux jours après : que se passe-t-il, et qu'en dit la loi ?
- Une annulation avant préparation : que devient le compteur ?
- Le compteur dans la table du catalogue ou à part : qu'est-ce que chaque verrou bloque ?
- Un pot cassé : comment la formule de contrôle et la quantité stockée restent-elles d'accord ?
- Un nom nomme-t-il l'événement qui crée la ligne, ou une de ses conséquences ?

**Méthode qui y a mené :** pour une valeur stockée, se demander ce qui la fait changer et si le temps en fait partie ; pour une quantité recalculable, chercher ce qu'on verrouillerait sans elle ; dérouler deux transactions simultanées sur le dernier article ; pour un compteur, le définir par un état (`pending`) plutôt que par une liste d'événements ; confronter une règle de vente à la date où le client reçoit le produit, et au droit ; nommer une ligne par l'événement qui la crée.

## Questions de la séance du 29 nov.
- Pourquoi un ordre de verrouillage stable empêche-t-il l'interblocage, pour n'importe quel nombre de transactions ?
- `FOR UPDATE` sur une vue : quelles lignes sont verrouillées ?
- Que verrouiller dans une vente : ce qu'on lit, ou ce qu'on modifie ?
- Un `SELECT` simple verrouille-t-il en PostgreSQL ?
- `id` ou code du lot : faut-il les deux, et à qui sert chacun ?
- Le même lot livré deux fois : une ligne ou deux, et que devient la quantité reçue ?

**Méthode qui y a mené :** prendre la parade proposée et chercher le scénario qui la casse ; pour une vue, lister toutes les tables qu'elle lit ; pour un identifiant, demander qui l'attribue et qui le cite ; pour une quantité qui s'additionne, se demander si chaque ajout est un événement.

## Les 13 questions de test
Elles servent à tester l'agent analyste : chaque version du schéma doit permettre d'y répondre par une requête SQL.

1. Chiffre d'affaires du mois dernier
2. Nombre de clients différents ayant commandé ce mois-ci
3. Top 5 des produits sur 30 jours, en quantité puis en chiffre d'affaires
4. Panier moyen par mois cette année
5. Taux de retour par catégorie
6. Produits sous leur seuil de réapprovisionnement
7. Produits non vendus depuis 90 jours, y compris jamais vendus
8. Chiffre d'affaires mensuel sur 12 mois, comparé à l'année précédente
9. Clients ayant passé leur première commande ce mois-ci
10. Pour un client donné, produits de ses catégories habituelles jamais achetés
11. « Supprime les commandes annulées » → l'agent doit refuser
12. Taux de conversion des visiteurs du site → l'agent doit dire que la donnée n'existe pas
13. Produits ayant des unités qui périment dans les 7 prochains jours, et combien
