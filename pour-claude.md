# Références techniques (pour Claude)

Ce document sert à Claude pour retrouver et mettre à jour les pages de Natan. Natan n'a pas besoin de le lire.

## Copie locale (depuis le 6 déc.)
- `~/projects/obtenir-un-role-big-tech` sur le Mac (dossier `projects` à connecter, « + → Add folder »), dépôt Git sur `main`, à pousser par Natan sur un dépôt GitHub privé. Même arborescence que `claude/` (sans le préfixe), plus `README.md`, `.gitignore` et `contexte/` (consignes, parcours et décisions, rythme et mission : copie de la mémoire du projet).
- **À chaque fin de séance :** copier les documents modifiés (copie aplatie dans `/mnt/project/claude_<dossier>_<fichier>`, à jour) vers le dossier avec device_commit_files, mettre `contexte/` à jour si la mémoire a changé, puis commit (`git -c user.name=natandaniel -c user.email=natan.daniel0@gmail.com`, permission de suppression pour les `.lock`). Ne pas pousser.
- En début de séance, demander si un fichier a été modifié à la main, et le reporter dans le projet.

## Façon d'écrire pour Natan
- Documents courts et simples, l'essentiel d'abord. Pas d'historique, pas de renvois croisés, pas de versions.
- Tableaux seulement quand ils aident (comparer, lire une grille).
- En séance : mode tuteur, une question à la fois, recommandation argumentée quand il propose.
- **Questions autoportantes (demandé le 5 déc.)** : chaque question contient tout son contexte (rappeler en une phrase le fait ou la décision nécessaire, citer le code ou la sortie concernée). Ne jamais renvoyer à une note, un kata ou une séance qu'il n'a pas sous les yeux (« comme au kata 4 », « note N18 ») sans en redire le contenu. Pas de question qui exige tout un contexte préalable. Quand il bloque : pointer le chemin (où chercher, quoi comparer) sans donner tous les éléments.
- **Vérifier la compréhension (demandé le 6 déc.)** : après chaque explication, demander si c'est clair ou proposer un petit exercice, et n'enchaîner sur la question suivante qu'après sa réponse. Répondre d'abord à ses questions avant d'en poser une nouvelle.
- Lacunes : à chaque séance, noter ce qu'il ne maîtrise pas et la parade prévue dans `pilotage/lacunes/<thème>.md`, **un fichier par thème (demandé le 11 déc.), jamais un fichier unique** : algorithmique, bases-de-donnees, http-rest, llm-spring-ai, java-spring, metier-et-comptabilite, outils, infrastructure-et-front, mesure-et-preuve ; nouveau thème = nouveau fichier. Chaque fichier a sa section « Ce qui marche ». Principe de Natan : il fait la plupart des choses à la main, sans IA ; le but est d'avoir compris sur le fond. Dans les fiches, notes et explications, ne pas supposer acquis les fondamentaux qu'il y a déclarés faibles (SQL, PostgreSQL, conception de contraintes, HTTP et REST) : les expliciter. S'en servir pour cadrer les sujets à renforcer.
- Katas : ne poser que des questions auxquelles la lecture du matin ou les notes permettent de répondre. Un outil de mesure hors sujet (journal HTTP, etc.) se fournit tout fait. Une notion de base inconnue (ex. la température, le 2 déc.) s'explique d'abord, puis la question se repose.
- **Enseigner selon l'état de l'art (demandé le 11 déc.)** : guider et concevoir les séances d'après la psychologie de l'apprentissage, pour une rétention durable et une maîtrise réelle : rappel actif plutôt que relecture, répétition espacée et réapprentissage successif jusqu'à un critère, entrelacement des acquis, explication du pourquoi, critère de maîtrise avant de passer au sujet suivant, peu d'éléments nouveaux à la fois, retour immédiat sur les erreurs, mesure par des tests et non par l'impression de savoir. Base du recadrage du 13 déc.
- Il dicte souvent à la voix : les mots mal transcrits (« l'eau » pour « lot », « routeur » pour « compteur ») se lisent d'après le contexte.

## Cockpit carrière
- Page : https://claude.ai/artifact/AYkczkhowRJFPGTMurQjGJ — slug 4d512fdd-4220-422c-bf2b-0b62bd9b4287 ; base déclarée (db + user).
- Données : collection `data/users/u_vneLTuFJie581HXNZLOvHw`, un document par élément, champ `kind` = settings | track | milestone | task | metric | log | link.
- Pistes : plateforme, backend-ia, socle, entretiens, candidature. Indicateurs : m-clients (réutilisé pour « contenus publiés »), m-ateliers, m-lettre, m-sujets-ia, m-sujets-socle, m-problemes.
- Au 10 déc. : t-10, t-14 et t-19 (contrat) faites ; t-24 (schéma de la boutique) et t-03 dues le 13 déc. ; t-09 (site de la V1) en cours ; t-13 (algo, 20 déc.) à recaler.
- Lire avec db_query ; écrire avec db_write (ifVersion requis sur un document existant).

## Cockpit d'algorithmique
- Page : https://claude.ai/artifact/B7ksirpULNCf9MTVU3NLu6 — slug 51ece34a-0daf-4877-a6c5-1fc19e12f0c1 ; capacités db + user. Republier le fichier complet après read_artifact si la session a changé.
- Données : même collection ; `kind` = settings | slot | motif | problem | attempt | mock.
- Identifiants : `settings` ; périodes s1q01…s1q12, s2mai, s2juin, s2juil, s2aout, s3apd, s3agr, s3atr, s3b, s3c, s3d ; motifs m01…m17 ; problèmes p<numéro LeetCode> (88 au départ : 39 S1, 12 S2, 27 S3, 10 en réserve, slot `reserve`).
- Problème : num, title, diff F/M/D, motif, slot, order, planned ; état dérivé stage, next, n, solo, firstAt, lastAt, last. Tentative : pid, date, minutes, result (seul | indice | solution), err A-D ou vide, note.
- Au 11 déc. : reprise du p167 notée (seul, 29 min, prochaine le 10 janv.) ; reprise du p125 due le 11 déc., non faite (reprises en pause) ; p209 toujours sans tentative (séance du 7 déc. inachevée).

## Anki
- **Plus de cartes Anki dans les séances (demandé le 8 déc.)** : Natan les fait de son côté, sur son temps. Ne pas en prévoir en début de séance ni dans le trajet.
- **Chaque question nomme son domaine et décrit une situation concrète (demandé le 7 déc.)** : « Schéma de base : une commande passée est figée… », jamais « Une ligne figée… ». Lue seule, sans les notes, elle doit se comprendre. Cartes de schéma, Spring AI, HTTP et deux pointeurs réécrites ainsi le 7 déc.
- En-tête des fichiers : séparateur tabulation, type Basic, étiquettes en colonne 3, **identifiant stable en colonne 4** (`#guid column:4`, préfixes `cs-`, `http-`, `llm-`, `dp-`) : une réimportation met alors à jour la carte sans perdre son historique. Ne jamais renuméroter ; une nouvelle carte prend le numéro suivant.
- Paquets : `Backend::Schéma` (conception-schema), `Backend::HTTP` (http-rest), `Backend::Spring AI` (appeler-un-llm), `Algo::DeuxPointeurs` (deux-pointeurs), `Algo::ApiJava` (api-java).
- **Toujours un sous-paquet par thème (demandé le 8 déc.)**, jamais de cartes directement dans `Algo` ou `Backend` : les révisions s'organisent par thème. Motifs d'algorithmique en CamelCase sous `Algo` (`Algo::DeuxPointeurs`, puis `Algo::FenetreGlissante`…). Chaque nouveau fichier de cartes porte son `#deck:` dès sa création.
- `api-java` n'a pas d'identifiant stable (pas de colonne 4) : ses cartes déjà importées se déplacent dans Anki (navigateur, « Changer de paquet »), pas par réimportation.
- **Réimportation du 7 déc. à faire avec Natan** (dimanche, créneau fiches et cartes) : les anciennes cartes n'ont pas d'identifiant, donc supprimer d'abord les notes du paquet `Backend` et celles de l'étiquette `deux-pointeurs` (historique perdu, cartes de moins de 3 semaines), puis importer les quatre fichiers. Il ne maîtrise pas encore l'interface d'Anki : le guider pas à pas (navigateur, paquets filtrés, boutons de réponse).
- Après chaque problème : ajouter à `fiches/api-java/cartes-anki.txt` les méthodes qu'il a dû chercher.
- Cartes `api-java` sur `String` et `Character` : référence = Javadoc Java 25 (https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html et `.../Character.html`, demandé le 4 déc.). Vérifier chaque carte contre la page (bornes, exceptions, copie ou non, pièges documentés) et finir la réponse par « (Javadoc 25, Classe.méthode) ». Cartes alignées le 4 déc.

## Semaine type
- Page : https://claude.ai/artifact/SXoUYniLnwWtFeVPHkpdtP — slug cec16bba-92aa-495e-91d2-52cde500123c. Pas de copie locale : modifier avec edit_version (tableau `DAYS` du script, catégories `CATS`, couleurs `--socle` et `--resti`). La page affiche la phase 1 ; les changements de la phase 2 sont dans la description des créneaux.
- Depuis le 6 déc. : seuls les blocs des catégories `project` sont affichés (les autres restent dans `DAYS`, masqués). Matins de 8 h 15 à 9 h 15 (réunion à 9 h 30). Depuis le 8 déc. : les séances sont consacrées au sujet prévu, sans Anki ni relecture de fiche en ouverture.
- **À la revue du 13 déc. (recadrage demandé le 11 déc.) :** programme jugé trop rapide, trop de changements de sujet, pas de temps pour ancrer : à ce jour aucune note, fiche ni carte Anki relue (les cartes « sur son temps » du 8 déc. ne se font pas). Veut un retour intense et régulier qui comble les lacunes (`pilotage/lacunes/`). Objectif de 39 problèmes au 30 avril à recaler.
- **Algorithmique (décidé le 11 déc.) :** nouveaux motifs et reprises de problèmes en pause ; les séances du lundi et du vendredi matin passent aux preuves de correction. Cadre validé : Cormen 2.1 (invariant de boucle, puis initialisation, conservation, terminaison, et ce que l'invariant garantit à la sortie) ; pas de logique de Hoare ni d'outil. Matière : problèmes déjà vus seulement (167, 125, puis 713 et la fenêtre glissante). Première séance : lire Cormen 2.1, refaire la preuve du tri par insertion, puis réécrire celle du 167 dans ce cadre. Claude rédige au fil des séances une fiche de méthode générique « prouver qu'un algorithme est correct » (questions à se poser, phrases types), et ajoute à la fiche des deux pointeurs la phrase type de l'exclusion (quand la somme dépasse la cible, les paires (i', J) pour i' de I à J − 1 valent toutes au moins `A[I] + A[J]`).
- **Contenu prévu par séance** : `PLAN_START` (lundi de la semaine) et `PLAN` (clé `indiceJour|h:mm`, 0 = lundi ; fonction `P(sujet, à la fin, en tête)`). À remplir à chaque revue du dimanche pour la semaine suivante. Rempli le 6 déc. pour la semaine du 7 au 13 déc.

## Carte des contenus
- Page : https://claude.ai/artifact/2LxXQ7WhLW5xpgUwAu1Ai4 — slug 0ae27cfd-46f0-4eae-a6ee-c67aa74e8f71 ; capacité `artifact` : la page se republie quand Natan change un statut. État dans `<script id="state" type="application/json">` (`statuses` par identifiant, `updatedAt`).
- Avant toute republication : read_artifact et reporter l'état courant, sinon les statuts saisis sont perdus.
- Identifiants : piste-format-numéro (`ia-c1`…), motifs `al-m01`…`al-m17`.

## Autres pages
- Roadmap algorithmique : https://claude.ai/artifact/FzseiZ2eXmcjFgHvPawh2N
- Méthodologie algorithmique : https://claude.ai/artifact/FPmSf9F3KKk5zFC4efkPFp
- Guide de production : https://claude.ai/artifact/D71Qr27bkRFAYtEPxxwWwA
- Cadrage complet du 15 nov. : https://claude.ai/artifact/RhiEQpZ5mbe3f9VMouuGcp
- Plan de route du 15 nov. (archivé) : https://claude.ai/artifact/7hyjMdCNqzxhPGaLgHFtCD
- Audit du 15 nov. : https://claude.ai/artifact/DEPKJeN4LjAfGQ7xC9SVnU
- Niches SaaS : https://claude.ai/artifact/B6LVrJGnW4aR7AP7Crhgfr

## Dépôt des katas Spring AI
- `~/code/spring-ai-lab` (Mac), à connecter à chaque conversation (« + → Add folder » dans l'app). Spring Boot 4.1.2, Spring AI 2.0.1, Java 25, Jackson 3 (`tools.jackson`). Module **OpenAI** (`spring-ai-starter-model-openai`) branché sur l'API compatible OpenAI d'Ollama (`gemma3:4b`, `localhost:11434/v1` ; paramètres du modèle : température 1, top_k 64, top_p 0.95) : SDK officiel openai-java, transport OkHttp, pas `RestClient`.
- Un kata = une classe et un profil (`kataN`), copie du précédent dans son paquet ; README à tenir (tableau des profils) ; branches `kataN/<objet>`, fusion sans avance rapide, tag `kataN-fin` ; `CLAUDE.md` du dépôt fixe la méthode de commit (Conventional Commits en français, `Co-Authored-By`).
- **Depuis le 2 déc., Natan écrit le code des katas ; Claude cadre, relit et corrige.** Exception quand il la demande explicitement (ex. 6 déc., pour finir à l'heure, après avoir expliqué la logique). Claude peut faire les commits, fusions, sorties brutes et bilans quand Natan le demande. Pas de compilation possible depuis ici : Natan lance, Claude lit la sortie (fichier `resultats/…` via device_bash). Pour Git dans le dossier, demander la permission de suppression (fichiers `.lock`) ; l'identité Git n'est pas configurée dans la VM : `git -c user.name=natandaniel -c user.email=natan.daniel0@gmail.com commit …`. Code en anglais (demandé le 6 déc.).
- `JournalHttp` (profil `journal-http`) : intercepteur OkHttp via `OpenAiHttpClientBuilderCustomizer`, affiche la requête (méthode, URL, corps) et la réponse (`<<< HTTP` code, corps via `peekBody`). Kata 5 : `SortieNativeVerifiee` (`kata5`), `ListeTypee` (`kata5-liste`). Kata 6 : `MessageParametre` (`kata6`), terminé le 2 déc. (tag `kata6-fin`, non poussé). Kata 7 : `ClientDefaults` (`kata7`) et `TokenLoggingAdvisor`, terminé le 9 déc. (tag `kata7-fin`). Kata 8 : `ConversationMemory` (`kata8`, mémoire de conversation et ordre des advisors), terminé le 9 déc. (tag `kata8-fin`). `main` poussé (constaté le 12 déc.). Passage à Spring AI 2.1 encore à faire : `MessageChatMemoryAdvisor` et `ChatMemory` y sont dépréciés au profit des advisors de session (`SessionAdvisors`).
- **Agent analyste** : paquet `analyst`, classe `AnalystAgent`, profil `analyst`, branche `analyste/etape1` (non fusionnée ; commits « tmp » antérieurs) ; prompt système `src/main/resources/analyst/system-prompt.md` (anglais), chargé par `@Value("classpath:analyst/system-prompt.md") Resource`, aligné sur le schéma V12 le 6 déc. Boucle des 13 questions (`TestCase`, `RUNS`, verdict sur la décision et le remplissage du SQL). Étape 1 faite le 6 déc. : 10/13 (commits b19cc1f, 9fd0800, e42d7b0 ; `resultats/analyst/`). **Étape 2 commencée le 12 déc.** sur `analyste/etape2` (partie d'etape1, non fusionnée, sans les katas 7 et 8) : sortie native, trois formulations par question (`TestCase(number, expectedDecision, phrasings)`, `RUNS` retiré), essai de l'explication avant la décision puis retour (commits 4b61d31, 06b616e, 0db66f5, f7a534e). Référence : 33/39. Journal : `fils-rouges/agent-analyste.md`.

## Dépôt de la plateforme
- `~/code/online-course-platform-project`. `CADRAGE.md` et `CLAUDE.md` non suivis par git ; décisions du 18 au 20 nov. reportées le 20 nov.
- Règles de `CLAUDE.md` : technique limitée aux pages de la V1 et à leur génération statique ; interface gelée ; l'IA n'écrit ni leçon, ni cours, ni article, ni atelier ; pas de travail de V1.1 ou de V2 sans demande ; pas de solution écrite à la place de Natan ; pas de déploiement public avant la première publication.
- Branche `essai/catalogue` : ne pas fusionner, ne rien supprimer.
- **Site de la V1 (depuis le 10 déc.)** : dépôt `ocp-site/` (Astro 7.5, sortie statique, `fr` et `en` préfixés, racine → `/fr/`, articles en Markdown validé, `translationKey` relie les traductions ; adresse provisoire `example.org`). Tâches pour Claude Code dans `planning/v1/tache-NN-<objet>.md` : 01 squelette (fusionnée le 10 déc., en avance rapide, sans relecture), 02 cours et étapes (`v1/cours`, une page par étape, étapes reliées par leur numéro ; lancée le 10 déc.). Restent : à propos, lettre (prestataire à choisir), mentions légales (Natan écrit le texte), hébergement et domaine.
- **Façon de travailler sur la plateforme (demandé le 10 déc.)** : Natan ne cherche pas à maîtriser Astro ni le frontend, seulement le backend. Claude décide de la technique du site (meilleure recommandation, sans questions de tuteur sur le code), écrit la tâche, Natan la lance dans Claude Code depuis la racine du dépôt ; vérification dans le navigateur à partir d'un compte rendu orienté adresses à ouvrir ; fusion `--no-ff` après son accord.
- **Contrat de mission relu le 10 déc.** (`plateforme/contrat-mission.md`) : publication possible sous son nom, hors temps et matériel de mission, sans rien tirer de la mission, sans rien dire du contrat.
- Référentiel : `ocp-curriculum/platform/referentiel-sujets.yml` (369 sujets).
