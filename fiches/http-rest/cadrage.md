# HTTP et REST — cadrage

Validé le 30 novembre 2026. Piste socle ; sert l'API de la boutique.

## Le diagnostic du 30 novembre
- **Acquis** : la méthode d'une création (`POST`), le code 201, `Content-Type`, le corps JSON, `Authorization: Bearer`.
- **À apprendre** : la structure exacte d'un message (version, `Host`, ligne vide), les en-têtes de réponse (`Location`), la sémantique des méthodes et ses conséquences (un `POST` rejoué crée un doublon), le rôle de l'ETag, les contraintes REST au-delà de « sans état ».

## Les notions
1. **Le message HTTP** : structure, en-têtes courants, négociation du format (`Accept`, `Content-Type`).
2. **La sémantique des méthodes** : sûre, idempotente, cachable ; `PUT` ou `PATCH` ; rendre un `POST` idempotent par une clé.
3. **Les codes d'état** : les classes ; choisir entre 200, 201, 204, 400, 401, 403, 404, 409, 412, 422.
4. **Les erreurs** : un format normalisé, *Problem Details*.
5. **Modéliser des ressources** : URI, collections, sous-ressources, actions qui ne sont pas du CRUD (payer, annuler).
6. **Requêtes conditionnelles et cache** : ETag, `If-None-Match` (304), `If-Match` (412, verrouillage optimiste), `Cache-Control`.
7. **Collections et évolution** : pagination, filtres, tri ; faire évoluer une API sans casser ses clients.
8. **Les contraintes REST** (Fielding) : ce qu'elles sont, et pourquoi l'hypermédia est rarement appliqué.

Hors sujet : OAuth2 et le contenu des JWT (Spring Security, plus tard ; on garde seulement l'en-tête et la différence entre 401 et 403), les détails internes d'HTTP/2 et d'HTTP/3, TLS, GraphQL, gRPC. Le schéma de données est l'entrée du sujet, pas son contenu ; les DTO Java viennent avec Spring MVC.

## Les sources, une séance du lundi soir chacune
- **30 nov.** (notion 1) : [MDN, HTTP messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages), sans la partie HTTP/2.
- **7 déc.** (notion 2) : [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), §9 (propriétés et définitions des méthodes).
- **14 déc.** (notions 5 et 7) : [Google AIP](https://google.aip.dev/general) 121, 122, 131 à 136, 158, 180.
- **21 déc.** (notions 3, 4 et 6) : RFC 9110, §13 (requêtes conditionnelles) et §15 (codes d'état) ; [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) ; AIP 155.
- **28 déc.** (notion 8) : [thèse de Fielding](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm), §5.1.

`Idempotency-Key` n'est qu'un brouillon de l'IETF (version 07, octobre 2025), pas une norme.

Les katas du vendredi soir : concevoir des morceaux de l'API de la boutique avec ce qui a été lu le lundi.

## L'épreuve finale
90 minutes, sans IA ; RFC et AIP permises. Écrire, en requêtes et réponses HTTP brutes, le contrat du cycle de vie d'une commande :
- création, rejouable sans doublon ;
- lecture ;
- liste paginée et filtrée ;
- modification protégée contre les écritures concurrentes ;
- paiement et annulation ;
- les erreurs.

Puis le défendre à l'oral en 5 minutes. Pas d'OpenAPI : il vient avec Spring MVC.

## Les dates
- Épreuve réussie au 31 décembre au plus tard.
- Sujet acquis à la reprise à 30 jours réussie, vers la fin janvier.
