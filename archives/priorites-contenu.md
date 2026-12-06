> **Archivé le 22 novembre 2026.** Remplacé le 19 novembre, pour l'usage du temps, par `claude/plans/roadmap-competences.md`. Conservé pour l'historique (état du référentiel, choix des langages).

# Priorités de contenu — d'après le référentiel de sujets (17 novembre 2026, proposition de Claude, révisée le même soir)

Source : `ocp-curriculum/platform/referentiel-sujets.yml` et `referentiel-capacites.yml` du dépôt (lus le 17 nov. au soir), dossiers `ocp-curriculum/lessons/`. Cadre : décision du 17 novembre (`claude/pilotage/cadrage-2026-11.md`) — version 1 en lecture seule (articles transversaux, cours, exercices corrigés dans le navigateur), en anglais et en français ; IA et algorithmique d'abord ; cadence à calibrer fin décembre (`claude/archives/roadmap-plateforme.md`).

## État du référentiel
| Domaine | Sujets | Leçons prévues | Leçons rédigées |
|---|---|---|---|
| 0 Système et réseau (shell, Linux, SSH, IP/TCP/DNS, HTTP et REST, TLS) | 7 | 57 | 7 |
| I Langage Java, JVM, bibliothèque standard | 166 | 1 433 | 128 |
| II Outillage (Git, Maven, tests, qualité…) | 29 | 232 | 50 |
| III Conception logicielle | 31 | 259 | 0 |
| IV Frameworks backend (Spring, Jakarta EE, Quarkus, Micronaut) | 21 | 170 | 0 |
| V Données (SQL, JPA, NoSQL, réplication…) | 23 | 178 | 0 |
| VI Tests au-delà de l'unitaire | 2 | 14 | 0 |
| VII Sécurité applicative | 7 | 49 | 0 |
| VIII Livraison et déploiement | 9 | 68 | 0 |
| IX Exploitation en production | 20 | 153 | 0 |
| X Systèmes distribués | 10 | 74 | 0 |
| XI IA dans le développement | 4 | 32 | 0 |
| XII Algorithmique et structures de données | 10 | 91 | 0 |
| XIII Performance Java | 6 | 53 | 0 |
| XIV Conception de systèmes à grande échelle | 23 | 203 | 0 |
| **Total** | **369** | **≈ 3 040** | **185** |

**Lecture.**
1. Les 185 leçons rédigées sont toutes en Java de base et en outillage (le territoire de t1). L'IA et l'algorithmique partent de zéro : on génère leur base en arrière-plan au moment de les commencer.
2. La génération est rapide (Claude Max) ; le goulot est ta lecture, ta pratique et ta validation en deux langues. Le référentiel reste une carte, pas un carnet de commandes : on choisit dans l'ordre ci-dessous.
3. Le référentiel d'algorithmique suit un manuel universitaire (flot maximal, NP-complétude, Rabin-Karp, arbres rouge-noir et B) ; il ne contient pas les motifs d'entretien (deux pointeurs, fenêtre glissante, sommes préfixes, retour sur trace, recherche dichotomique sur la réponse) que suit `claude/plans/roadmap-algo.md`.
4. L'évaluation des réponses d'un LLM manque toujours au domaine XI (déjà relevé par l'audit) ; c'est le jalon IA d'avril 2027.
5. Le contenu existant et la chaîne de production sont en français ; il faut désormais produire en anglais et en français.

## Priorités proposées

### Niveau 1 — version 1 (nov. 2026 → mars 2027), au rythme de ce que tu apprends
**IA (piste IA, 3 h, puis rédaction sur les créneaux plateforme)**
| Ordre | Sujet | Leçons | Pourquoi maintenant |
|---|---|---|---|
| 1 | `calling-llms` — LLM en Java : prompts, sortie structurée, flux, mémoire | 9 | Commencé le 21 nov. ; jalon IA du 31 déc. ; le moins traité en Java |
| 2 | `ai-assisted-development` — Assistant de code IA : instructions, relecture, agents | 10 | Ta pratique quotidienne ; la demande la plus forte (Claude Code) ; l'angle « relire, reconnaître un code plausible mais faux » est ce que le marché valorise |
| 3 | `retrieval-augmented-generation` — RAG : embeddings, base vectorielle, découpage | 6 | Jalon IA de février |
| 4 | Évaluation des réponses d'un LLM (sujet à créer) | — | Jalon IA d'avril ; quasi absent en Java |
| plus tard | `llm-tools-and-mcp` — outils, MCP, boucle d'agent | 7 | Jalon IA de fin 2027, à avancer si la demande le justifie |

**Algorithmique (piste entretiens, 2 h, puis rédaction sur les créneaux plateforme)**
| Ordre | Contenu | Pourquoi |
|---|---|---|
| 1 | Série d'articles « motifs d'entretien en Java », un motif par quinzaine, au rythme de `claude/plans/roadmap-algo.md` (Q1 : introduction et deux pointeurs) | Écrit après avoir travaillé le motif ; tes fiches de motif en sont la matière ; énoncés et exemples à toi, jamais ceux de LeetCode |
| 2 | `algorithm-analysis` — complexité, pire cas, coût amorti (11 leçons) | Chaque article de motif s'appuie dessus |
| ensuite | `basic-data-structures`, `heaps-and-sorting`, `graph-traversal`, `dynamic-programming-and-greedy`, `search-trees`, `shortest-paths` | Utiles en entretien |
| en dernier | `flows-and-hard-problems`, `pattern-search`, `divide-and-conquer` | Peu demandés en entretien |

**Articles transversaux candidats** (les plus partageables) : reconnaître un code Java plausible mais faux écrit par une IA ; obtenir une réponse structurée d'un LLM en Java (Spring AI 2) ; complexité amortie expliquée avec ArrayList ; @Transactional qui ne marche pas sur un appel interne ; le N+1 de JPA.

### Niveau 2 — après la version 1 (printemps-été 2027, mode réduit)
`http-and-rest-design` (10), `spring-transactions` (6), `persistence-context-and-fetching` (9), `spring-dependency-injection` (7), `spring-mvc-api` (10), `spring-security` (8). Ce sont tes lacunes déclarées et les douleurs classiques des développeurs Spring.

### Niveau 3 — saison 3 (automne 2027, préparation Google)
Conception de systèmes (domaine XIV) : `system-design-method`, `back-of-envelope-estimation`, `caching-at-scale`, `consistency-models`, `unique-id-generation`, etc. À écrire pendant que tu les prépares.

### Niveau 4 — plus tard ou jamais
Quarkus, Micronaut, Jakarta EE, SAML, Spring Batch, Kafka Streams, exploitation, etc.

### t1 et le Java de base — plus tard (décision de Natan, 17 nov.)
Ni étudié ni publié avant la version 1. Ensuite, publication sélective de ce qui intéresse un développeur expérimenté (Java moderne : records, types scellés, filtrage par motif, threads virtuels).

## Langages de programmation (question du 17 novembre)
Proposition : **Java en positionnement, concepts en écriture, Python seulement en complément.**
- Garder Java comme identité : c'est ta niche (« l'IA en Java » est peu traitée ; « l'IA en Python » est le marché le plus saturé, voir E1 : ≈ 146 000 inscrits pour le premier cours LangChain contre ≈ 8 760 pour Spring AI).
- Écrire chaque article autour du concept (HTTP, complexité, RAG, évaluation sont indépendants du langage), avec le code en Java.
- Ajouter un onglet Python seulement là où il élargit l'audience sans diluer la niche : surtout l'algorithmique. Coût faible dans un site statique ; l'exécution multi-langage n'arrive qu'en version 2 (Isolate ou Judge0 savent le faire).
- Pas de cours entiers dans d'autres langages : ton objectif est la profondeur, et tu dis toi-même ne pas encore maîtriser Java en profondeur. Disperser maintenant reproduirait une connaissance superficielle sur plusieurs langages.
- À revoir au bilan de septembre 2027, d'après les pages que les lecteurs lisent vraiment.
