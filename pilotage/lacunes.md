# Mes lacunes

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce document à chaque séance.

**Principe (29 nov.) :** je fais la plupart des choses à la main, sans IA. Le but est d'avoir compris sur le fond ; la mémoire se ravive ensuite.

## Bases de données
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

## Métier et comptabilité
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Chiffre d'affaires distingué des recettes « à cause des retours » : les recettes sont les encaissements, le chiffre d'affaires les ventes acquises à la livraison | Agent analyste, 5 déc. | Carte Anki |
| Les frais de service comptés d'abord dans le chiffre d'affaires d'un produit : ils appartiennent à la commande | Agent analyste, 5 déc. | Convention écrite dans le prompt de l'agent |
| Vol cité comme événement de stock : il ne se constate pas, il se découvre à l'inventaire (écart) ; mise au rebut oubliée | Boutique, 6 déc. | Motifs `breakage`, `discarded`, `inventory_gap` dans le schéma |

## HTTP et REST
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

## LLM et Spring AI
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Température inconnue : génération jeton par jeton, tirage au sort, `top_k`, `top_p` | Kata 6, 2 déc. | Expliqué en séance ; note N22, cartes Anki |
| Qui décide d'une option absente de la requête : attribuée à Spring Boot, alors que c'est le serveur (Ollama) | Kata 6, 2 déc. | Note N22 ; réflexe : ce qui ne part pas dans la requête n'est pas décidé par le client |
| Preuve de cause : retirer la source supposée plutôt que changer sa valeur | Kata 6, 2 déc. | Note N21, carte « méthode » |
| Qui remplit un champ : une date mise dans le record que renvoie le modèle, alors qu'elle appartient au code | Agent analyste, 5 déc. | Réflexe : un champ du record = un choix du modèle |
| Décision oubliée dans le record (requête seule) alors qu'elle avait été trouvée le 28 nov. ; enum d'abord nommée d'après la requête et non d'après la réponse | Agent analyste, 5 déc. | Journal de l'agent analyste |
| Explication qui reformule la question au lieu d'exposer les choix d'interprétation ; ce que lit le responsable (« je ne sais pas ») | Agent analyste, 5 déc. | Expliqué en séance ; question n° 11 du journal |
| Ambiguïté : `CLARIFICATION` choisie pour la constance, alors que la constance vient des conventions écrites dans le prompt | Agent analyste, 5 déc. | Journal de l'agent analyste |
| Prédiction donnée sans sa raison (deux fois : « a », « oui ») : une prédiction sans mécanisme ne s'apprend pas, juste ou fausse | Kata 7, 8 déc. | En séance : chaque prédiction s'accompagne de son « parce que » |
| Cru que l'advisor voit le message déjà complété de la consigne de format ; `responseEntity` désigné comme celui qui la colle, alors qu'il la dépose dans le contexte et que le dernier maillon de la chaîne l'ajoute | Kata 7, 8 déc. | Note N26, cartes ; expérience faite le 9 déc. : prédiction juste et justifiée |
| Rôle de la réponse du modèle donné comme `system` au lieu d'`assistant` ; historique d'abord réduit au seul premier message user | Kata 8, 9 déc. | Note N28, cartes llm-037 ; retrouvé juste après une piste |
| Cru que l'ordre d'écriture dans `defaultAdvisors(a, b)` fixe l'ordre des advisors, alors que seul `getOrder()` compte | Kata 8, 9 déc. | Note N27, carte llm-035 ; réflexe : chercher la valeur d'ordre, ne pas la supposer |
| Modifications faites dans la classe du kata précédent (copie de même nom dans un autre paquet) | Kata 8, 9 déc. | Réflexe : vérifier le paquet du fichier ouvert avant d'éditer |

## Java et Spring
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Génériques à l'exécution : effacement de type (`List<Ma>` ne devient que `List`), sous-classe anonyme qui garde le type générique (`ParameterizedTypeReference`, les `{}`), lecture par réflexion (`getGenericSuperclass()`) | Spring AI, Output Converters, 1er déc. | Note N16 de « appeler un LLM », carte Anki ; constaté en kata le soir même (note N19) ; `ParameterizedTypeReference` encore employé pour un type non générique le 2 déc. ; tutoriel Java d'Oracle, pages « Type Erasure » et « Restrictions on Generics », créneau à fixer |
| `Resource` confondue avec son contenu : `String.valueOf(resource)` donne sa description, pas le texte du fichier ; `classpath:` part de `src/main/resources/` (sous-dossier oublié) | Agent analyste, 5 déc. | Carte Anki ; vérification par `journal-http` |

## Algorithmique
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| API Java sans autocomplétion (`String`, `Character`, collections) : `isLetterOrDigit`, `toLowerCase` encore cherchés le 4 déc. alors que leurs cartes existent | 125, 27 nov. et 4 déc. | Cartes `api-java`, enrichies à chaque problème ; les revoir chaque jour (5 min) |
| Erreurs de structure de boucle : condition d'arrêt, pointeur qui n'avance pas ; variables lues une fois avant la boucle au lieu de l'être à chaque tour | 125, 27 nov. et 4 déc. | Écrire le squelette d'abord (sauté le 4 déc.), puis dérouler un cas de 2 éléments |
| Coût caché en espace : `toCharArray()` copie la chaîne (O(n)) quand `charAt` suffit (O(1)) | 125, 4 déc. | Carte `api-java` ; annoncer l'espace auxiliaire avant de coder |
| Énoncé exact d'un invariant et argument de terminaison | 167, 29 nov. | Notes N3 et N4 des deux pointeurs |
| Borne exacte d'un variant : « n tours » au lieu de n − 1, écart j − i confondu avec la taille du tableau | Variant du 167, 30 nov. | Phrase type du variant dans la fiche de la fenêtre glissante |
| Argument d'agrégat incomplet : la borne de `left` donnée, mais pas sa monotonie (il ne recule jamais), sans laquelle la borne ne prouve rien ; « `left` s'arrête à `right` » alors qu'il peut aller à `right + 1` (fenêtre vide) | Fenêtre glissante, 4 déc. | Phrase type de l'agrégat dans la fiche ; Cormen 17.1 |
| Prouver qu'un comptage est exact (partition par indice de fin) : vu sur un exemple de 3 éléments avant de le prouver en général | Fenêtre glissante (713), 30 nov. | Preuve en deux temps, couverture puis disjonction, dans la fiche |
| Décroche sur une preuve écrite avec des indices (l', r) | Fenêtre glissante (713), 30 nov. | Claude : exemple chiffré d'abord, puis une seule variable nommée en mots ; notation minimale |
| Hypothèse exacte d'une propriété : « ce sont des entiers » au lieu de « tous ≥ 1 » pour la croissance du produit | Fenêtre glissante (713), 30 nov. | Toujours citer la contrainte de l'énoncé qui rend la propriété vraie |
| Généralisation abusive : « premier élément ≥ k, donc aucune solution » | Fenêtre glissante (713), 30 nov. | Chercher un contre-exemple avant d'affirmer |

## Outils
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Anki : interface encore obscure (paquets, paquets filtrés, navigateur de cartes, boutons de réponse) | Séance, 7 déc. | Prise en main guidée dimanche 13 déc., avec la réimportation des cartes réécrites |

## Infrastructure et front
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Terraform, manifestes Kubernetes (PodDisruptionBudget), templates Argo CD, règles d'alerte Grafana : écrits en s'inspirant de l'existant, sans autonomie | LinkedIn, 3 déc. | Réviser les bases de Terraform (state, plan, modules) avant un entretien |
| React : bases seulement (composants, props, hooks), code écrit surtout avec l'IA | LinkedIn, 3 déc. | Quelques heures de révision si un poste visé l'exige |

## Mesure et preuve
| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Conclusion plus forte que les données : « c'est SQS, pas le scaling » sur un seul gros lot à 2 pods ; « proportionnel au volume » contredit par les lots moyens | LinkedIn, 3 déc. | Formuler ce que la mesure isole vraiment (la refonte, pas la technologie) ; chercher le chiffre qui contredit avant de conclure |
| Souvenirs chiffrés invérifiables (150 Go de RAM, aucune interruption chez SFR) | LinkedIn, 3 déc. | Règle : un chiffre écrit = une requête ou un mécanisme que je sais expliquer |

## Ce qui marche
- L'intuition algorithmique : approche juste trouvée seul sur le 125 et le 167.
- Le squelette avant le code : 7 minutes de codage sur le 167, contre 30 sur le 125.
- Reprise du 125 réussie seul en 18 minutes (contre 50 avec indices le 27 nov.) : les trois pièges de la première tentative évités (4 déc.).
- Fenêtre glissante : l'idée de l'agrégat (borner le total des tours du `while`, pas chaque tour) trouvée seul ; coût constant par pas de la fenêtre fixe vu seul (4 déc.).
- L'exigence de preuve : repère seul que le cours LeetCode affirme sans prouver (30 nov.).
- Variant de boucle trouvé seul sur le 167 (30 nov.).
- HTTP : bons réflexes d'usage (méthode, 201, `Bearer`) et risque de doublon d'un `POST` rejoué vu seul (30 nov.).
- HTTP : après une lecture, structure du message juste et formes de la cible (origine, absolue) retenues (30 nov.).
- HTTP, kata du 4 déc. : `client_id` et prix laissés hors du corps (le client vient du jeton) ; `Accept` mis d'emblée ; phrase de raison ignorée par les programmes ; `GET` de relecture juste du premier coup, à partir de `Location`, sans en-têtes de contenu ; réponse au signalement d'un retour juste sans indice (`POST` justifié, 201, `Location`, `Date`, en-têtes de contenu seulement s'il y a un corps).
- HTTP, restitution du 7 déc. : « sûre » (le journal n'enfreint rien) et idempotence (l'effet sur le serveur, pas la réponse ; DELETE 204 puis 404) justes du premier coup ; risque d'un GET d'annulation suivi par un robot vu seul ; PUT idempotent et POST non, justifiés juste ; clé d'idempotence placée d'emblée dans un en-tête.
- Spring AI : chaîne `ChatClient` → `Prompt` → `ChatModel` → `ChatResponse` reconstituée après une seule lecture (1er déc.).
- Spring AI : prédictions justes avant exécution (schéma en A et en C, `List.class` contre `ParameterizedTypeReference`) ; distingue seul l'envoi d'une contrainte de son application, et en déduit la preuve (1er déc.).
- Voit seul qu'un champ absent d'une `Map` donne un `null` qui peut éclater plus loin (1er déc.).
- Kata 6 écrit seul (2 déc.) : template paramétré, délimiteurs et options trouvés dans la documentation, sans aide sur l'API ; options portables choisies d'emblée.
- Contradiction entre un exemple et le schéma repérée seul ; source de `MEUBLE` trouvée seul ; prédiction juste sur `maxTokens` (raison de fin, jetons, exception) (2 déc.).
- Mesure de la refonte SQS (3 déc.) : lots en échec exclus, comparaison à taille égale, nature des lots vérifiée, exports lancés seuls isolés pour écarter l'attente ; retire seul la V1 et les chiffres dont il doute.
- Agent analyste (5 déc.) : défense en profondeur vue seul (une permission peut changer par erreur) ; coût d'une description structurée constaté seul en écrivant la logique de la n° 10, logique SQL juste ; mois renvoyé par `current_date` en UTC trouvé juste ; date du jour passée en paramètre trouvée seul pour rendre les tests reproductibles ; prompt sorti du code d'emblée ; `@Value` sur `Resource` trouvé dans la documentation ; prompt vérifié avec `journal-http` avant de juger la réponse.
- Boutique (6 déc.) : réservation au niveau du produit à l'achat et choix des lots à la préparation proposés seul (conception standard) ; scénario des lignes fantômes déroulé juste ; annulation trouvée comme troisième événement du compteur ; idée d'une règle en base (trigger) proposée seul ; compteur placé hors de `products` et justifié par ce que bloque chaque verrou ; casse et écart d'inventaire trouvés ; `remaining_quantity` justifiée seul par la simplicité de la vue et le coût de maintenance.
- Kata 7 (8 déc.) : découpage réglages par défaut / valeurs par appel juste du premier coup, date du jour exclue des réglages par défaut avec la bonne raison ; méthodes `default…` et advisor (`CallAdvisor`, `nextCall`, jetons) écrits seul ; contexte retrouvé avec un indice.
- Kata 8 (9 déc.) : modèle sans état et liste complète du fil (avec un indice) trouvés ; prédiction juste et justifiée sur l'advisor placé avant le dernier maillon ; mémoire de conversation écrite seul à partir de la documentation ; question pertinente sur la consigne de format dans l'historique ; `Ordered.HIGHEST_PRECEDENCE` trouvé juste ; constante passée en `static` seul.
