# HTTP et REST — notes essentielles

## La sémantique des méthodes (RFC 9110, §9 ; PATCH : RFC 5789)

| | Sûre | Idempotente | Cachable |
|---|---|---|---|
| GET | oui | oui | oui |
| POST | non | non | en théorie seulement |
| PUT | non | oui | non |
| PATCH | non | non | en théorie seulement |
| DELETE | non | oui | non |

**Sûre.** Le client ne demande aucun changement d'état et n'en attend aucun. Le serveur garde le droit d'avoir des effets de bord (journal, compteur de vues), sous sa propre responsabilité. Conséquence : n'importe quel programme (robot d'indexation, préchargement, antivirus qui ouvre les liens d'un e-mail) envoie des GET sans précaution. Une action qui modifie l'état ne passe donc jamais par un GET, même derrière un lien : le lien ouvre une page de confirmation, l'action part en POST.

**Idempotente.** L'effet *voulu* sur le serveur est le même après une requête ou après dix. La réponse peut différer : `DELETE` répond 204, puis 404, et reste idempotent. Conséquence : quand la connexion coupe avant la réponse, le client peut renvoyer une requête idempotente sans risque.

**Cachable.** GET et HEAD. POST et PATCH seulement si la réponse porte une fraîcheur explicite et un `Content-Location`, ce que presque aucun cache n'applique. PUT jamais : un PUT réussi invalide au contraire ce que les caches gardaient pour l'URI.

**PUT ou POST.** Avec PUT, le client choisit l'URI : elle *est* la ressource, et le corps porte son état complet. Avec POST, l'URI visée est la collection : le serveur choisit l'adresse et l'annonce dans `Location`. Critère : le client connaît-il l'adresse de la ressource ?

**PUT ou PATCH.** PUT envoie l'état final, PATCH décrit des changements. « Ajouter un article », appliqué deux fois, en ajoute deux : PATCH n'est pas idempotent. Il le devient avec une requête conditionnelle (`If-Match` sur l'ETag).

## Rendre un POST rejouable : la clé d'idempotence
- Le client génère une valeur unique (UUID) **avant** le premier envoi et la renvoie **identique** à chaque nouvel essai, dans l'en-tête `Idempotency-Key`. Pas un compteur de tentatives : il change d'un envoi à l'autre, et tous les clients enverraient « 1 ».
- Le serveur enregistre la clé avec la réponse produite. S'il la revoit, il ne refait rien et renvoie la réponse enregistrée.
- Une clé est rattachée au client qui l'envoie et gardée un temps limité (ex. 24 h). La même clé avec un corps différent est une erreur du client, à refuser.
- `Idempotency-Key` est un brouillon de l'IETF, pas encore une norme ; Stripe et d'autres l'utilisent.

## Pièges
- Croire que « sûre » interdit tout effet de bord : elle porte sur ce que demande le client.
- Juger l'idempotence sur la réponse plutôt que sur l'état du serveur.
- Croire PUT cachable, ou PATCH idempotent.
