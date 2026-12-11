# Lacunes : HTTP et REST

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

Cadré le 30 nov. : `fiches/http-rest/cadrage.md`. Notes : `fiches/http-rest/notes.md` (7 déc.). Cartes : `fiches/http-rest/cartes-anki.txt`.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Structure exacte d'un message : version, chemin, `Host`, ligne vide | Diagnostic, 30 nov. | Corrigé après MDN le même soir ; le 4 déc., version oubliée en tête de la ligne d'état puis retrouvée, ligne vide d'abord mal placée puis juste |
| `Host` : cru inutile avec une URL absolue (30 nov.) ; schéma mis dedans, `Host: https://…` (4 déc.) | Réécriture, 30 nov. ; kata, 4 déc. | Carte Anki ; juste dans le `GET` du 4 déc. |
| `Location` : oublié trois fois sur un 201 (30 nov., 4 déc. malgré l'indice), puis mis sur un 200 en réponse à un `GET` ; placé seul et juste sur le 201 suivant (4 déc.) | Diagnostic et réécriture, 30 nov. ; kata, 4 déc. | Cartes Anki (201 et 3xx seulement) ; à replacer sans indice au kata du 11 déc. ; AIP 133 le 14 déc. |
| `Content-Length` : valeur en « 100Kb » au lieu d'un nombre exact d'octets | Kata, 4 déc. | Carte Anki |
| En-têtes de réponse mal compris : `Server` pris pour le nom de la machine, `Cache-Control` pour la durée de vie de la ressource ; `Date` inconnu, oublié une fois après correction, puis placé seul | Kata, 4 déc. | Cartes Anki ; `Cache-Control` avec RFC 9110 §13 le 21 déc. |
| Corps d'une création : adresse de livraison oubliée ; `id` ambigu dans une ligne de commande (ligne ou produit ?) | Kata, 4 déc. | Relire le schéma avant le kata ; nommer par ce que l'identifiant désigne (`product_id`) |
| Représentation lue : état et date d'achat oubliés ; adresse aplatie alors qu'elle était regroupée à l'aller ; montants en nombres | Kata, 4 déc. | Cartes Anki ; réflexe : que veut savoir celui qui relit ? |
| Sémantique des méthodes : pas vu qu'un `POST` rejoué crée un doublon ni comment l'éviter ; `CREATE` cité comme méthode | Diagnostic, 30 nov. | Lu le 7 déc. (RFC 9110 §9) : doublon vu ; la clé d'idempotence retrouvée seulement avec un indice |
| Clé d'idempotence d'abord décrite comme un **compteur de tentatives** ; il faut une valeur unique, identique à chaque envoi | Restitution, 7 déc. | Notes ; cartes ; à mettre en œuvre au kata du 11 déc. (création rejouable) |
| Tableau des méthodes : **PUT cru cachable**, **PATCH cru idempotent et cachable** | Restitution, 7 déc. | Notes ; cartes ; question d'ouverture du kata du 11 déc. ; `If-Match` le 21 déc. |
| HTTP présenté comme protocole de transport | Diagnostic, 30 nov. | MDN le 30 nov. |
| « Sans état » mal formulé : confondu avec l'état du serveur au lieu de l'état de la conversation | Diagnostic, 30 nov. | Fielding §5.1 le 28 déc. |
| ETag : rôle inconnu (cache et verrouillage optimiste) | Diagnostic, 30 nov. | RFC 9110 §13 le 21 déc. |
| En-tête ou corps : un paramètre d'API JSON (`response_format`) cherché dans un en-tête, alors qu'il est dans le corps | Kata IA, 1er déc. | Carte Anki ; à revoir avec RFC 9110 le 7 déc. (ce que portent les en-têtes, ce que porte le contenu) |

## Ce qui marche
- HTTP : bons réflexes d'usage (méthode, 201, `Bearer`) et risque de doublon d'un `POST` rejoué vu seul (30 nov.).
- HTTP : après une lecture, structure du message juste et formes de la cible (origine, absolue) retenues (30 nov.).
- HTTP, kata du 4 déc. : `client_id` et prix laissés hors du corps (le client vient du jeton) ; `Accept` mis d'emblée ; phrase de raison ignorée par les programmes ; `GET` de relecture juste du premier coup, à partir de `Location`, sans en-têtes de contenu ; réponse au signalement d'un retour juste sans indice (`POST` justifié, 201, `Location`, `Date`, en-têtes de contenu seulement s'il y a un corps).
- HTTP, restitution du 7 déc. : « sûre » (le journal n'enfreint rien) et idempotence (l'effet sur le serveur, pas la réponse ; DELETE 204 puis 404) justes du premier coup ; risque d'un GET d'annulation suivi par un robot vu seul ; PUT idempotent et POST non, justifiés juste ; clé d'idempotence placée d'emblée dans un en-tête.
