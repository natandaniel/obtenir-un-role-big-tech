# Étude — applis grand public et places de marché B2B (24 novembre 2026)

Document complet : https://claude.ai/artifact/GRdbsf34Y5mJpb8bTDiHLU
Suite de `claude/etudes/niches-saas.md`.

Cadre posé par Natan : réflexion libre, sans contrainte de temps ni de technique ; projet qu'il piloterait par la parole, avec une orchestration d'agents pour tout le technique ; s'engage seulement si l'idée tient la route. Objectif : des centaines de milliers d'euros par an, activité licite (abonnement ou achat, ni publicité non maîtrisée, ni hasard payant, ni intérêt). Exclu par Natan (24 nov.) : toute application payante autour de la religion.

## Conclusion
- Les places de marché B2B offrent les meilleures chances ; le grand public a le plafond le plus haut, mais l'argent y est très concentré (17 % des nouvelles applis atteignent 1 000 $/mois en 2 ans, 4,6 % atteignent 10 000 $).
- B2B : 1) app Jira/Confluence Cloud (Atlassian) — retenue ; 2) app Shopify — à creuser ; 3) app monday.com — à creuser.
- Scan B2B : on paie pour combler un manque de la plateforme sur une tâche dont quelqu'un répond (tests, temps facturé, rapports, documents, automatisation). Catégories Atlassian dominées par des acteurs installés (Xray, Tempo, eazyBI, draw.io, ScriptRunner) ; plaintes = hausses de prix (ScriptRunner +233 % en 2025). Les revenus vont aux applis anciennes (Shopify : 16 applis = 40,6 % du revenu, appli médiane 2 500–5 200 $/mois). Meilleure entrée : quand la plateforme rebat les cartes (fin de Connect le 31 janv. 2027, fin de Data Center en 2029).
- Point à vérifier : publier une appli Atlassian demande une entreprise ; l'entreprise individuelle suffit-elle ?

## Premiers résultats (24 nov.)
- **B2B — piste retenue : recréer dans Confluence Cloud les macros utilisateur de Data Center.** L'outil de migration d'Atlassian ne les transfère pas ; des clients en ont 20+ sur des milliers de pages. Concurrents faibles : User Macro for Confluence Cloud (73 installations, 4,3/5, 16 avis), Macro Studio (1 installation). API Forge : faisable pour ce que la macro affiche elle-même ; impossible de modifier le reste de la page ou de produire un saut de page. Atlassian documente une migration des macros d'une appli Data Center (Java) vers une appli Forge : atout pour Natan. Limite : demande liée aux migrations, en baisse après 2029.
- B2B — à surveiller : outil qui repère les macros cassées après migration (deux développeurs dessus, index des macros prévu par Atlassian). Écartées : galerie d'images (déjà comblée), macros retirées peu utilisées (index de pages, contributeurs, labels liés), grosses applis Connect (Structure, BigPicture).
- B2B — non fait : liste des 952 applis Connect abandonnées ; l'API Marketplace refuse les robots, à extraire depuis le poste de Natan.
- **Grand public — les deux thèmes sont écartés.** Identification de plantes : la version honnête existe et elle est gratuite (Pl@ntNet, Google Lens, iNaturalist). Nettoyage du téléphone : des dizaines d'applis à achat unique sorties en 2026 ; l'argument « honnête » ne distingue plus. Plus aucune piste grand public ; il faudrait scanner d'autres catégories.
- Écartés plus tôt : scan de documents, nutrition, méditation, photo IA, localisation familiale ; à surveiller : synthèse vocale, langues.
- Ce que Claude ne peut pas faire à la place de Natan : contacter les administrateurs, publier les contenus de test, accéder aux bases payantes ou aux pages qui exigent un navigateur.

## Prochaine étape B2B
Contacter 5 à 10 administrateurs Confluence en cours de migration (communauté Atlassian, LinkedIn) avec une page d'attente sur les macros utilisateur. Critère : 3 clients prêts à tester.

## Question ouverte
Viser la voie aux meilleures chances (B2B) ou celle au plafond le plus haut (grand public) ? Après vérification, seule la voie B2B a une piste concrète.
