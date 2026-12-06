# Profil LinkedIn — brouillons

**Publié le 3 décembre (vers 23 h), sans prévenir le réseau** : profil principal en français (titre, Infos, expériences Agregio, PlaniSense et TotalEnergies avec intitulés « Ingénieur logiciel (backend) »). Profil secondaire en anglais créé avec le titre anglais. Les expériences ont un onglet « English » dans leur formulaire : elles sont traduisibles. Les textes anglais ci-dessous (version longue) ne sont pas en ligne ; à resserrer comme le français avant de les publier.

## Règles
- Rien sur la plateforme ni sur les projets personnels.
- Rien de confidentiel pour le client : aucun nom interne d'application, des ordres de grandeur plutôt que des volumes exacts, aucun montant en euros.
- Chaque ligne doit pouvoir se défendre pendant dix minutes de questions en entretien.

## Agregio Solutions — Software Engineer, backend (freelance), depuis février 2026

```
Agregio Solutions (EDF group) is France's leading renewable energy aggregator, selling the output of thousands of wind and solar sites on the electricity markets.
I build the back-office platform that computes each producer's monthly settlement (remuneration and penalties under their contract terms) from market prices, power curves and production forecasts.

• Made the settlement engine scale out: computation and bulk exports fanned out through AWS SQS across Kubernetes pods → the slowest bulk exports cut from nearly 30 min to under 3 min, 400+-invoice settlement batches from about 3 min to 30 s (median); tasks now survive a pod restart and a new batch can start while another is running.
• Fixed the import of market activation files, whose varying date formats blocked whole settlement batches → from 10 blocked batches in 8 months to none in the following 6.
• Implemented the compensation and negative-price penalty rules for a new contract type, corporate PPAs, and ran the import of 3 years of invoice history for its progressive rollout → 100% of corporate PPA invoices computed by the platform since March 2026.
• Delivered end to end the billing change for feed-in-premium producers required by new grid-operator rules (RTE, May 2026) on negative prices: penalties when a producer keeps injecting during a curtailment order, from the dispatch-order API client to the settlement rules, exports and front end (ramp neutralisation co-developed); first billed in October 2026.
• Industrialising flexibility billing, until now run on Python scripts: daily ingestion of RTE balancing prices (Kotlin) and a Java API, replacing a manual import; next, automated data collection, settlement and reports.

Also: upgraded the production Aurora PostgreSQL cluster from 14 to 18 ahead of the February 2027 end of standard support; set up the team's end-to-end test foundation (Playwright, Cucumber, WireMock, GitLab CI); Java 17 → 25; packaged the team's Claude Code skills as a shared plugin.
```

Ligne de stack retirée le 3 décembre pour tenir sous 2 000 caractères (la section Compétences la couvre) : Java · Spring Boot · Kotlin · AWS (SQS, Lambda, Aurora) · Kubernetes · PostgreSQL · Playwright · GitLab CI.

## PlaniSense — Software Engineer (freelance), avril 2025 – janvier 2026

Brouillon du 26 novembre, tiré du dépôt (`~/code/PlaniSense`) et de `software-engineering/entretien.md`. Environ 1 150 caractères (limite LinkedIn : 2 000).

```
PlaniSense publishes production-scheduling and MRP software for manufacturers. I was the main developer of its rollout at a French confectionery manufacturer running SAP, through its first release and into day-to-day operation.

• Built the two-way SAP integration (SAP JCo, RFC): master data, routings, bills of materials and MRP requirements in; production orders, BOM changes, work centres and planners' comments back to SAP.
• Built and stabilised the planners' alerts on the scheduling Gantt chart: projected stock and stock coverage, component availability against the BOM, equipment overload (sweep line over order intervals), shelf-life and storage-time limits; then alerts that planners can customise and close.
• Delivered the scheduling rules the plant asked for: daily staffing limits, exclusion constraints between products, tank storage, scrap rate.
• Shipped on 4-week release cycles with hotfixes in between, working directly with the project manager and the customer.

Also: a scheduling proof of concept for an aerospace prospect.

Java · Spring Boot · SQL Server · Liquibase · SAP JCo · SAPUI5 · JavaScript
```

Sources : 255 commits d'avril 2025 au 9 janvier 2026 ; 239 des 278 commits du projet client depuis janvier 2025 sont les tiens (≈ 86 %). Moitié Java, moitié JavaScript (SAPUI5) : d'où « Software Engineer » sans « backend ». Intégration SAP : `Sap/Transaction/*` (CreateProductionOrder, EditProductionOrderBom, GetMaterialBom…), tickets #14744, #17134, #17862, #17863, #15598. Alertes : #16107 (équipements), #15411 (DLC max), #15476, #16177, #16186 (délais), #16345 (personnalisation), #16306 (solder). Règles : #14739, #15406, #17135, #18537. Release `v1.0.0` le 9 mai 2025. POC : décembre 2025.

## TotalEnergies — Software Engineer, backend (freelance), 2019 – 2024

Brouillon du 26 novembre, tiré des dépôts (`~/code/sismage`, `wish-engine`, `wish-back`, `wish-front`, `wish-infra`) et des notes `software-engineering/totalenergies/`. Environ 1 900 caractères : proche de la limite, ne rien ajouter sans retirer.

```
In TotalEnergies' Exploration & Production R&D, I was the main developer of a generative-design tool that helps reservoir engineers place new wells: it generates, ranks and evaluates well-pattern scenarios on 3D reservoir models. It started as a module of TotalEnergies' in-house geoscience desktop software and moved to a cloud platform on Azure.

• Industrialised a research prototype into a production module of the desktop software (Java, Swing), orchestrating its generative-design pipeline: constraints shrink the search space, each remaining cell is scored on several criteria, the Pareto front is extracted, then the well pattern is designed and evaluated. Swapped the Pareto sort for a linear-memory version that stops at the first front, to address out-of-memory failures on large reservoir models.
• Built its exploration workflows: designs of experiments (Latin hypercube), iterative optimisation (CMA-ES) that confirms the best candidates across several geological realisations, re-evaluation of existing well designs.
• Moved the computation core to the cloud: created 7 of the engine's 11 Spring Boot services, run as Airflow jobs on Kubernetes or as Azure Functions, with inputs and outputs on Azure Blob Storage.
• Co-developed the REST API that configures, launches, monitors and cancels these runs (Spring Boot, MongoDB): Azure AD token validation, REST compliance for the corporate API gateway, OpenAPI, integration tests.
• Connected the engine to the reservoir-simulation platform: transfer of simulation decks and results, automated post-processing and reports.

Also: performance and memory work on the engine; releases of the engine and API (v1.2 to v4.5 in 2024); a connector between the desktop module and the new web app.

Java 17 · Spring Boot · Azure Functions · Airflow · Kubernetes · MongoDB · Azure Blob Storage · GitHub Actions
```

Sources (521 commits au total) :
- **Module desktop** (2019 – décembre 2024) : jusqu'à mi-2020, tu développais sur une branche à part, absente de ce dépôt ; d'où un premier commit visible en juillet 2020. Depuis, 190 des 335 commits du module sont les tiens, premier contributeur. Intégration dans le logiciel le 23 novembre 2020 (55 000 lignes), nouveau workflow itératif en mars 2021 (tu as créé la fonction objectif CMA-ES), MeanSeeker en mai 2022 (créé par toi), puis environ 150 tickets : exploration interne (DOE), CMA-ES et MeanSeeker (WISH-689, 693, 696), cherry picking (WISH-550, 565, 599), contraintes (offset aux drains existants, trajectoires montantes), graphe depuis un connection set, RQI de distances aux puits existants, nommage des puits et complétions.
- **Moteur cloud** (juin 2023 – décembre 2024) : 177 des 470 commits, premier contributeur. Premier PR du dépôt (7 juin 2023, 62 000 lignes : services RQI et design de pattern). Tu as créé 7 des 11 modules de processus : rqi-computation, well-pattern-design, experimental-design-computation, sim, sim-post-processing, create-resqml-metadata, create-connection-set-from-graph. Optimisations : WISH-1301, 1378, 1764 (mémoire), 1962 (re-calcul des RQI). Versions 1.2.0 (février 2024) à 4.5.0 (novembre 2024).
- **API REST** : 142 des 486 commits, premier contributeur ; le passage à Spring a été lancé par un collègue (avril 2023). Validation du jeton (WISH-1458), conformité REST pour la passerelle d'API (WISH-1819), Swagger (WISH-1820), annulation d'un workflow (WISH-2043), transfert et post-traitement des simulations (WISH-2038, 1796, 1938, 2234), tests d'intégration du contrôleur des runs, README.
- **Hors de ta part** : l'infrastructure (Terraform, Helm, workflows de déploiement : 1 153 commits d'un collègue, 1 de toi) et le front React (9 commits de toi sur 386).

## Compétences (section Compétences, à l'écrit seulement ce que tu peux défendre)
Java 25, Spring Boot, Kotlin, PostgreSQL, AWS (SQS, Lambda, RDS, Aurora), Kubernetes, Terraform, InfluxDB, Airflow, GitLab CI, Playwright.

Décidé le 3 décembre : CDK retiré (jamais écrit) ; Helm retiré ; Terraform gardé (ressources écrites chez Agregio : secrets, SQS, S3 ; revues de code) ; React et TypeScript retirés (bases seulement, profil centré backend).

## Résumé et titre (titre recommandé le 3 décembre ; ajouter l'IA, par exemple « LLM apps with Spring AI », quand un premier projet public existera)

```
Backend Software Engineer · Java, Spring Boot, Kotlin · AWS, Azure, Kubernetes · 9 years of experience · Energy
```

```
Backend software engineer, 9 years in Java. I build and run the services behind complex business processes in energy (TotalEnergies, Agregio) and telecom (SFR).

• Main backend developer, over 5 years and several team changes, of a well-placement design tool in TotalEnergies' R&D; moved its computation core from a desktop module to Spring Boot services on Azure (Airflow, Azure Functions, Kubernetes).
• Built SFR's customer-activation and fibre-equipment (OLT) migration workflows as graphs of Java microservices.
• At Agregio (EDF group), building the monthly settlement platform for renewable producers: scale-out through SQS (slowest bulk exports from ~30 min to under 3 min), new contract types, a regulatory billing change.

Stack: Java 25, Spring Boot, Kotlin, REST, OAuth2, PostgreSQL, MongoDB, AWS, Azure, Docker, Kubernetes, CI/CD.
Engineering degree, Télécom SudParis.
```

## Version française (en ligne depuis le 3 décembre, version resserrée de 23 h)

Choix du 3 décembre : une ligne vide entre les réalisations ; retirés à la demande de Natan (jugés mineurs) : correction du parseur des activations, migration Aurora PostgreSQL 14 → 18, Java 17 → 25, plugin de skills Claude Code. Gardé : le socle de tests de bout en bout. Retirés aussi (Natan ne veut pas se mettre en avant) : « principal développeur » et « renouvellements d'équipe » pour TotalEnergies. À reporter dans les textes anglais (« main developer »).

### Titre
```
Ingénieur logiciel backend · Java, Spring Boot, Kotlin · AWS, Azure, Kubernetes · 9 ans d'expérience · Énergie
```

### Infos
```
Ingénieur logiciel backend, 9 ans de Java. Je développe et fais tourner les services derrière des processus métier complexes, dans l'énergie (TotalEnergies, Agregio) et les télécoms (SFR).

• Chez TotalEnergies, développeur backend pendant 5 ans d'un outil de placement de puits pour la R&D ; passage de son cœur de calcul d'un module desktop à des services Spring Boot sur Azure (Airflow, Azure Functions, Kubernetes).

• Chez SFR, workflows d'activation des clients et de migration des équipements fibre (OLT), en graphes de microservices Java.

• Chez Agregio (groupe EDF), plateforme de facturation mensuelle des producteurs d'énergie renouvelable : passage à l'échelle par SQS (exports de masse les plus longs ramenés de près de 30 min à moins de 3 min), nouveaux types de contrats, évolution réglementaire de la facturation.

Stack : Java 25, Spring Boot, Kotlin, REST, OAuth2, PostgreSQL, MongoDB, AWS, Azure, Docker, Kubernetes, CI/CD.
Diplôme d'ingénieur, Télécom SudParis.
```

### Agregio Solutions — Ingénieur logiciel backend
```
Agregio Solutions (groupe EDF), premier agrégateur d'énergie renouvelable en France, vend la production de milliers de sites éoliens et solaires sur les marchés de l'électricité. Développeur dans l'équipe back-office (tech lead, 4 développeurs, product owner), je travaille sur la plateforme qui calcule la facturation mensuelle de chaque producteur.

• Passage à l'échelle du moteur de facturation (AWS SQS, Kubernetes) : lots de 400 factures et plus calculés en 30 s au lieu d'environ 3 min, exports les plus longs ramenés de près de 30 min à moins de 3 min ; tâches qui survivent au redémarrage d'un pod.

• Nouveau contrat (PPA d'entreprise) : règles de compensation et de pénalité sur prix négatifs, import de 3 ans d'historique ; 100 % de ces factures calculées par la plateforme depuis mars 2026.

• Règles RTE de mai 2026 sur les prix négatifs, de bout en bout : pénalités si un producteur injecte pendant un ordre d'arrêt, de l'API des ordres aux règles de calcul, aux exports et au front.

• Mise en place du socle de tests de bout en bout de l'équipe (Playwright, Cucumber, WireMock, GitLab CI).

• En cours : industrialisation en Kotlin de la facturation de la flexibilité, jusqu'ici faite par scripts Python : collecte des données (prix, courbes de charge, API internes et externes), calcul des rémunérations et pénalités, exports.

• Développement assisté par IA (Claude Code) à chaque étape : analyse des contrats, des règles réglementaires et des API, spécification, découpage en epics et user stories, implémentation.

Java · Spring Boot · Kotlin · AWS · Kubernetes · PostgreSQL · Claude Code
```

### PlaniSense — Ingénieur logiciel
```
PlaniSense édite un logiciel d'ordonnancement de production. Seul développeur affecté à un confiseur industriel équipé de SAP, j'ai intégré la solution et l'ai adaptée à ce client, de la première version à l'exploitation.

• Intégration bidirectionnelle avec SAP (JCo, RFC) : nomenclatures, gammes et besoins MRP en entrée ; ordres de fabrication et modifications renvoyés à SAP.

• Alertes des planificateurs sur le Gantt : stock prévisionnel, disponibilité des composants, surcharge des équipements, durées de vie ; alertes personnalisables.

• Règles d'ordonnancement de l'usine : effectifs, exclusions entre produits, stockage en cuves, taux de rebut.

• Livraisons toutes les 4 semaines, en lien direct avec le client.

Java · Spring Boot · SQL Server · Liquibase · SAP JCo · SAPUI5
```

### TotalEnergies — Ingénieur logiciel backend
```
À la R&D Exploration-Production de TotalEnergies, j'ai développé le backend d'un outil de design génératif qui aide les ingénieurs réservoir à placer de nouveaux puits sur des modèles 3D : d'abord module du logiciel de géosciences interne, puis plateforme cloud Azure.

• Industrialisation d'un prototype de recherche en module de production (Java, Swing) : orchestration de la chaîne de design génératif (contraintes, notation multicritère, front de Pareto, conception du schéma de puits) ; tri de Pareto en mémoire linéaire contre les dépassements de mémoire.

• Workflows d'exploration : plans d'expériences (hypercube latin) et optimisation itérative (CMA-ES) sur plusieurs réalisations géologiques.

• Passage du calcul au cloud : 7 des 11 services Spring Boot du moteur, exécutés en jobs Airflow sur Kubernetes ou en Azure Functions.

• API REST co-développée pour lancer, suivre et annuler les calculs (Spring Boot, MongoDB, Azure AD, OpenAPI), et connexion à la plateforme de simulation de réservoir.

Java · Spring Boot · Azure Functions · Airflow · Kubernetes · MongoDB
```

## État au 3 décembre, 23 h 30
- LinkedIn français et anglais en ligne : titre, Infos (ordre Agregio, TotalEnergies, SFR), expériences Agregio, PlaniSense, TotalEnergies, onepoint (intitulés « Ingénieur logiciel (backend) » / « (Backend) Software Engineer » ; mention « sans discontinuité de service » retirée de onepoint). Profil anglais : linkedin.com/in/…?locale=en_US. Textes en ligne = référence ; les blocs ci-dessous peuvent différer.
- Malt : titre « Développeur backend Java · Spring Boot · Kotlin », compétences clés (Java, Spring Boot, SQL, Kotlin, AWS), description, expériences Agregio (ajoutée), PlaniSense, TotalEnergies (React retiré). Reste : onepoint, catégorie principale (encore « Développeur full stack »).
- Adresse du profil : linkedin.com/in/natan-daniel (3 décembre). Compétences principales : Java, Framework Spring, SQL, Kotlin, Amazon Web Services.
- Stage CGI (FR et EN) et formation Télécom SudParis (FR : « Diplôme d'ingénieur, Informatique, architecture des systèmes distribués » ; EN : « Engineering degree (Master's level), Computer Science, Distributed Systems Architecture ») réécrits le 3 décembre, à relire par Natan.
- Fait aussi le 3 décembre : CNES et Bridges (FR et EN) ; Services (web et SaaS retirés, description backend ajoutée) ; Malt : onepoint, CGI, Bridges, formation en français, catégorie principale « Développeur Web Back-end » (full stack et front-end encore listés en secondaire).

## Prochaines séances : optimiser le profil au maximum
Point de départ mesuré le 3 décembre : 17 vues du profil et 26 apparitions dans les recherches sur 7 jours. Comparer dans 4 semaines.
1. Section Compétences complète (40 aujourd'hui) : retirer l'obsolète et l'indéfendable (TestNG, Eclipse, MySQL, React.js, Développement web…), ajouter ce qui manque (Kotlin, AWS, Kubernetes, Terraform, PostgreSQL, Playwright, Claude Code), rattacher chaque compétence aux expériences. Même travail sur Malt.
2. Mots-clés : vérifier titre, Infos et expériences contre 3 à 5 offres réelles visées (backend Java, big tech, Paris et Zurich) ; décider si « développeur Java » doit apparaître.
3. Section Sélection (Featured) : vide ; y mettre plus tard le dépôt de l'agent analyste ou un premier article Spring AI.
4. Recommandations : 4 reçues, toutes TotalEnergies ou plus anciennes ; en demander une à un collègue d'Agregio quand le moment s'y prête.
5. Bannière (image de bureau générique) et photo : à revoir.
6. Plus tard (2027) : « Open to Work » visible des recruteurs seulement, localisation, version anglaise des Services si besoin.
7. Malt : portfolio vide, catégories secondaires, compétences.

## Reste à faire
- Ingestion quotidienne des prix d'équilibrage RTE et API des prix moyens pondérés (livrées) : retirées de la ligne « En cours » le 3 décembre ; récit d'entretien n° 4.
- Claude Code chez Agregio : « améliorer nos métriques DORA » non écrit faute de mesure ; à ajouter seulement avec un avant/après (fréquence de déploiement, délai de mise en production).
- Anglais : resserrer les blocs anglais comme le français (mêmes retraits), puis les saisir dans l'onglet « English » de chaque expérience et des Infos.
- Compétences principales affichées : Java, Spring, JavaScript, SQL, React.js → aligner sur la liste du 3 décembre (retirer JavaScript et React).
- Section Services (« Développement web », « SaaS »…) : à revoir ou retirer.
- onepoint (SFR) : intitulé « Full Stack » et mention « sans discontinuité de service » encore en ligne ; à aligner.
- CPPA : le « +50 % » de sites (retiré du profil faute de place) : période et périmètre à vérifier avant de le citer en entretien.
- Parseur des activations : vérifier que les erreurs d'avant juin portent toutes sur les formats de date corrigés.
- Dates de mise en production de Java 25 et d'Aurora 18 (pour écarter leur effet sur les mesures SQS).
- Opérationnels : temps gagné sur l'import des prix d'équilibrage inconnu ; ligne reformulée sans chiffre le 3 décembre (industrialisation de la facturation de la flexibilité, en cours : collecte des données, calcul, exports Excel du rapport de production).
- Migration PostgreSQL : durée réelle de coupure ; ta part exacte (menée ou contribué).
- Tests de bout en bout : 5 ou 6 scénarios faits ? (« 13 prévus, 4 faits, 1 en plus » ne donne pas 6.)
- « CPPA de forme » : confirmer la traduction (shaped).
- Résumé : aucun chiffre pour TotalEnergies ni SFR (3 décembre) ; « no service interruption » retiré pour SFR (mécanisme oublié : à dire à l'oral comme souvenir seulement) ; titre fait.
- TotalEnergies : aucun chiffre sûr (le 3 décembre, Natan ne se fie plus au souvenir « 150 Go de RAM avant, machines de 32 Go après » : retiré). Ligne reformulée sans chiffre. Contexte pour l'entretien, à donner comme souvenir : moins d'une dizaine d'ingénieurs réservoir utilisateurs, études d'environ 2 jours lancées le vendredi soir, scénarios d'une trentaine de puits. Option, plus tard : mesurer sur données synthétiques la mémoire du tri quadratique contre `LinearFNDS` (un benchmark défendable, présenté comme tel), voire relancer un cas si des données de modèle subsistent dans le code récupéré.
- TotalEnergies : « split into batches » retiré le 3 décembre. Natan n'était pas seul sur la branche en 2020 (un collègue arrivé vers février 2020, resté un an) et pense que le découpage existait déjà à son arrivée. Git le fait apparaître entre juillet et novembre 2020 : ne pas le revendiquer.
- `entretien.md`, TotalEnergies (4.2 et 4.6) : « j'ai participé au cœur algorithmique du moteur » laisse croire que tu as écrit les algorithmes. Dire plutôt : « j'ai orchestré les calculs du design génératif ; j'ai réutilisé le Fast Marching de la bibliothèque mathématique du logiciel et remplacé l'implémentation du tri de Pareto ».
- PlaniSense : client anonyme (décidé le 3 décembre).
- PlaniSense : la `v1.0.0` du 9 mai 2025 est-elle la mise en production chez le client ?
- `entretien.md`, PlaniSense : il place la détection de surcharge d'équipement « côté backend Spring Boot » ; elle est écrite en JavaScript dans le front SAPUI5 (`ganttAlert.js`). À corriger avant le prochain entretien.
- La version française : brouillon du 3 décembre ci-dessous, à relire.
- L'adresse du profil : `linkedin.com/in/natan-daniel-ingenieur-developpeur-java-fullstack-senior-springboot-microservices` dit encore « fullstack ». La raccourcir, par exemple en `natan-daniel`.
- Relire la clause de confidentialité du contrat de mission (déjà prévu d'ici mi-décembre) avant de citer un montant, même en ordre de grandeur.

## Récits d'entretien (format STAR)
1. **Scalabilité** (le meilleur récit technique). S : le calcul d'un lot tournait dans un pool de 10 threads en mémoire, sur le seul pod qui recevait la requête ; un nouveau lot était refusé tant que le précédent tournait ; un redémarrage du pod perdait les tâches en attente ; chaque export tournait d'un bloc sur un seul thread, facture après facture. T : répartir la charge. A : une tâche (calcul) ou une facture (export) = un message SQS consommé par tous les pods, concurrence par pod dimensionnée sur le CPU et la mémoire, détection du dernier message par un compteur en base pour lancer le zip, tests adaptés (Docker Compose en local). Export fait en binôme : dire spontanément « fait en binôme ; ma part : … ». R : exports lancés seuls, P90 29 min → moins de 3 min (÷10,6), médiane ÷3,4 ; lots de calcul de 400 tâches et plus, médiane 3 min 14 → 30 s (÷6,5). Atouts : méthode (lots en échec exclus, taille comparable, nature des lots vérifiée, concurrence écartée), part du collègue (le passage à 4 pods) séparée. Questions à préparer : que se passe-t-il si un message est traité deux fois ? Le compteur du dernier message résiste-t-il à deux pods qui terminent en même temps ? Pourquoi 4 pods n'apportent-ils presque rien de plus que 2 (hypothèse : goulot en aval, InfluxDB ou API amont) ?
2. **Fiabilité**. S : des fichiers d'activation aux formats de date variés bloquaient des batchs entiers (environ 460 tâches en échec par batch). T : débloquer la facturation. A : le parseur accepte 4 formats. R : 3 776 tâches en échec sur 10 batchs entre octobre 2025 et mai 2026, 0 sur les 6 mois suivants. À ajouter : comment la cause a été trouvée, et ce qui empêche la récidive (tests sur les 4 formats, alerte).
3. **[À choisir : la migration des CPPA ?]**
4. **Industrialiser un processus métier** (facturation de la flexibilité). Découverte avec l'expert métier avant son départ, captation de son savoir, API des prix moyens pondérés adoptée par l'équipe métier. Il manque le temps gagné par les opérationnels.
5. **Candidat TotalEnergies : extraire un moteur de calcul d'un logiciel desktop vers le cloud.** Premier PR du moteur cloud, 7 services sur 11, orchestration par une API (statuts, annulation, fichiers sur Blob). Questions à préparer : comment couper les dépendances au logiciel desktop ? Comment suivre et annuler un run qui tourne dans un pod ? Pourquoi Airflow pour certains services et Azure Functions pour d'autres ?

## Gardé pour les entretiens, hors du profil
- **La mise en service de la facturation des CPPA, vérifiée le 3 décembre** : pas de double run mais une bascule progressive : en février 2026, Boba calcule 14 sites sur 64 (47 versions de facture, plus de 3 par site : la mise au point ; prévoir un exemple d'écart corrigé), puis 100 % dès mars. 994 factures historiques importées ; 54 régularisations calculées par Boba par-dessus une facture historique (périodes de 2025 à février 2026). Bascule pendant une croissance de plus de 50 % des sites. **Ta part** : codé les règles de compensation et la pénalité sur prix spot négatif (une condition, une nouvelle formule, deux formules révisées, une pénalité plafonnée), pas les formules de rémunération ; lancé les imports de l'historique (run), sans en écrire le code (écrit par des collègues). Sur l'avenant des pénalités sur arrêt (décision contractuelle d'Agregio rendue nécessaire par les règles RTE de mai 2026 sur les arrêts en prix négatifs, les arrêts décalés et la modulation, proposée aux producteurs en complément de rémunération indexé sur M0) : porté de bout en bout, exports compris ; neutralisation des rampes co-développée.
- **La mise en service de la facturation des CPPA** (travail d'équipe, notes du 26 novembre) : conditions et formules (pénalité sur prix spot négatif, version plafonnée, volumes de compensation), exports, pilotage du double run, migration de 3 ans d'historique ; 100 % des CPPA calculés par la plateforme depuis mars 2026, 70 à 90 factures par mois, en moyenne 7,6 M€ de rémunération nette par mois. À ne citer qu'en ordre de grandeur (« plusieurs millions d'euros par mois »), et seulement si le contrat le permet. Les écarts du double run n'ont pas été consignés ; la production garde les deux versions de février 2026 (58 historiques, 47 calculées). La neutralisation des rampes est un bon exemple de règle métier à expliquer.
- **La file SQS, mesurée (V2 du 3 décembre)** : mise en production le 11 mars 2026 ; passage à 4 pods du 15 au 22 du mois à partir du 7 avril, fait par un collègue. Méthode : lots sains seulement (au plus 20 % d'échec, un lot qui échoue au parsing se termine en quelques secondes), comparaison à taille de lot égale, trois configurations (sans SQS ; SQS sur 2 pods hors fenêtre, du 11 mars au 7 avril ; SQS sur 4 pods dans la fenêtre). La V1 (débit ×1,8, P90 220 s → 67 s, « 5 → 2 minutes ») mélangeait lots sains et lots en échec : abandonnée.
  - *Calcul, lots de 400 tâches et plus* : sans SQS, 7 lots, médiane 3 min 14, P90 3 min 36, 43 s pour 100 tâches ; SQS sur 2 pods, 1 lot, 25 s, 6,1 s pour 100 ; SQS sur 4 pods, 8 lots, médiane 30 s, P90 55 s, 6,3 s pour 100. Médiane ÷6,5, coût pour 100 tâches ÷6,8 (454 et 481 tâches en moyenne). Même nature de lots avant et après (même type de facture), avec 13 % de CPPA en plus après : comparaison plutôt défavorable à SQS.
  - *Calcul, lots moyens (150 à 399 tâches)* : médiane 37 s → 55 à 59 s (coût fixe de la file), P90 212 s → 79 à 100 s (÷2 à 2,7) ; 26 contre 21 s pour 100 tâches entre 2 et 4 pods. Avant SQS, la durée explosait avec le volume (environ 220 tâches en 37 s, environ 450 en 194 s). Après SQS, un lot moyen coûte encore plus par tâche qu'un gros lot (21 à 26 s contre 6,3 s pour 100) : « proportionnel au volume » n'est pas défendable, à ne pas écrire.
  - *2 contre 4 pods* : pas de gain mesurable au-delà de 2 pods, mais un seul gros lot sur 2 pods, et les 4 pods tournent pendant le pic de facturation. Dire « le gain vient de la refonte (file, répartition, concurrence) ; le passage à 4 pods n'ajoute pas de gain mesurable ».
  - *Export* : la durée part de la demande (date de création) jusqu'au dernier fichier créé. Sans SQS, 80 exports, 218 artefacts en moyenne, médiane 4 min 22, P90 27 min 53, 129 s pour 100 artefacts ; avec SQS, 96 exports, 226 artefacts, médiane 1 min 21, P90 2 min 48, 42,5 s pour 100. Avant SQS, jamais plus de 5 exports simultanés (limite : 10 threads) : aucune attente dans le pool. Exports lancés seuls : P90 29 min avant, médiane ÷3,4, P90 ÷10,6 : la mesure la plus propre. Avec SQS, les exports lancés en parallèle ralentissent un peu (P90 2 min 46 → 3 min 40), car ils partagent les consommateurs. Explication : la parallélisation (un message par facture au lieu d'un thread par export), pas la suppression d'une attente.
- **Le parseur des activations** : les 2 448 erreurs d'avril et mai expliquent la hausse des échecs de la phase C ; hors parsing, son taux tombe à environ 3,2 %, contre au moins 6,4 % pour la phase A. Réserve : si les opérationnels ont aussi changé leurs fichiers, une part du gain leur revient.
- **Les tests de bout en bout** : 5 fonctionnalités, 6 scénarios, 3 modes de rémunération couverts sur 7 (M0, spot, PPA de forme) ; ta part : le dépôt, l'outillage, l'infrastructure, le backlog et un scénario.
- **La migration PostgreSQL 14 → 18** : faite avant la fin du support standard d'Aurora PostgreSQL 14 (28 février 2027), après laquelle AWS bascule automatiquement vers un support étendu payant.
- Le bug du passage d'année (mois et années comparés séparément), corrigé avant la fin d'année : une histoire d'incident évité.
- L'étude sur le versionnage du modèle Excel, puis le découpage du service de règlement en deux (calcul et export, reliés par une API versionnée) : une discussion de conception.
- Le choix d'un service séparé pour la facturation de la flexibilité : embouteillage en staging, domaine métier différent.
- **La facturation du MA implicite à la baisse (en cours de développement au 3 décembre)** : remplace des scripts Python qui allaient chercher les données à droite et à gauche. Workflow : 1) entités d'ajustement (EDA) activées et valorisées sur la période, lues dans le service Market (composition comprise) ; 2) données de marché et du producteur : programmes d'appel envoyés à RTE avant l'ordre d'arrêt, prix spot, puissance minimale d'indisponibilité de pilotage (prise en compte dans les volumes ajustés et réalisés), courbes de charge, conditions contractuelles (coefficients des formules) ; 3) pénalités de défaillance, à partir des prix moyens pondérés exposés par un endpoint du service R2 ; 4) export Excel du détail de rémunération et de pénalité par producteur, et CSV des clés de répartition pour RTE. Architecture du MVP : deux services (artefacts de rémunération, puis exports) ; le calcul d'une EDA se lance en synchrone et calcule toutes ses installations dans le même processus ; répartition par SQS sur plusieurs pods prévue, comme pour la facturation classique. À reprendre quand les choix techniques seront faits. Questions à préparer : ta part exacte dans l'outil ; pourquoi le synchrone pour le MVP et ce qui casse en premier quand le volume monte.
- L'astreinte tournante (run manager) pendant les périodes de facturation.
- La copie quotidienne par Airflow des données d'écarts vers les environnements hors production.
- **TotalEnergies, les détails techniques** (déjà dans `software-engineering/totalenergies/`) : pipeline en chaîne de handlers, verrou sur les écritures partagées en multi-cas. Les noms internes (WISH, Sismage, la plateforme de simulation, INOX@SCALE, l'API Factory) restent hors du profil.
- **TotalEnergies, ta part réelle sur les algorithmes** (vérifié dans le code le 26 novembre) : tu as surtout orchestré les calculs et les processus du design génératif, sans écrire les algorithmes eux-mêmes.
  - *Fast Marching* : vient de la bibliothèque mathématique du logiciel (`FwkMath`, distances isotrope de Sethian et anisotrope) ; le module l'importe et l'applique au graphe du réservoir.
  - *Tri non dominé* : le prototype avait une version quadratique ; tu as intégré la variante « mémoire linéaire » de l'algorithme de Deb (FNDS) écrite par Maxim Buzdalov (`LinearFNDS`). **Ce n'est pas du n log n** : seul le tri lexicographique préalable l'est ; la comparaison reste en O(M·N²) dans le pire cas, M étant le nombre de critères. Le gain porte sur la mémoire, O(N²) → O(N), et, comme on ne calcule que le front 0, chaque cellule n'est comparée qu'aux cellules déjà retenues sur ce front, avec un arrêt dès qu'elle est dominée. Le découpage en lots tient parce que le front global est inclus dans l'union des fronts locaux : une seconde passe sur cette union suffit.
  - *Lots de tri, vérifié le 26 novembre* : `LinearFNDS` est déjà dans le dépôt en juillet 2020. Le découpage en lots de 20 000 cellules, avec la seconde passe sur l'union des fronts 0, apparaît en novembre 2020. Dans le module desktop, `rankPopulationWithNDS` est déclarée `static synchronized` : les lots sont soumis à un pool de threads mais triés l'un après l'autre. Le gain vient du découpage (des lots plus petits), pas du parallélisme. Le tri lui-même n'a pas besoin de ce verrou, car chaque appel crée sa propre instance ; reste à voir si la mise à jour des temps qui suit (`WishTimeUtil`) en avait besoin. Ce verrou a disparu dans le moteur cloud (ton PR de juin 2023, `WishNonDominatedSortingUtil`) : les lots y sont vraiment triés en parallèle. C'est un bon récit d'entretien si tu peux expliquer pourquoi il avait été mis.
  - Question probable : « Pourquoi ne pas avoir pris un algorithme en O(N log^(M-1) N) (Jensen, Fortin, Buzdalov) ? » Réponse à préparer, avec la vraie raison du choix de l'époque.
- **PlaniSense, la détection de surcharge** : balayage d'événements début et fin triés par date, compteur d'utilisations simultanées comparé à la capacité de l'équipement. Écrite côté front (JavaScript), pas en Java.
