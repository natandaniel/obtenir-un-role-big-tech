# Pistes d'articles sur Spring AI

Relevé du 25 novembre 2026, sur une trentaine de pages de la documentation de référence 2.1.0 (ton projet est en 2.0.1). C'est une lecture rapide : avant d'écrire, vérifie chaque « la doc ne dit pas » sur la page concernée. Un article ne s'écrit qu'après l'acquisition du sujet.

Deux sortes de pistes :
- **Trou** : la documentation ne traite pas la question.
- **À éclairer** : la documentation l'expose comme des faits ; un article le fait comprendre par une question, un schéma, une animation ou une expérience.

Une lecture ne trouve pas tout. Les comportements surprenants (le validateur qui rejette le bloc Markdown, par exemple) ne se voient qu'en pratiquant : chaque kata peut ajouter une piste.

## Les cinq premières
1. **Zéro exception n'est pas zéro erreur** (piste 1) : tes mesures sont déjà faites.
2. **Où part la requête ?** (piste 4) : le premier schéma animé, sur une notion que tu viens d'acquérir.
3. **Des jetons aux euros** (piste 7) : utile à tout développeur, et la documentation s'arrête aux jetons.
4. **Un petit modèle local avec Spring AI** (piste 8) : tu as rencontré les pièges toi-même.
5. **Tester une application Spring AI sans appeler le modèle** (piste 30) : le trou le plus large pour un développeur Java.

## Appeler un LLM (sujet en cours)

**1. Zéro exception n'est pas zéro erreur** — Trou
- La doc : la sortie native rend toute réponse invalide impossible à émettre. Rien sur les valeurs inventées pour remplir le schéma, ni sur la dégradation des réponses ; l'économie de jetons est affirmée sans mesure.
- Matière en main : A, B et C mesurés sur 10 annonces ; C sans exception mais avec des dates absurdes, environ 125 jetons contre 515 pour A. À refaire sur un second modèle.
- Matière du 12 déc. (agent analyste) : la sortie native corrige un JSON illisible, jamais une décision fausse ; le serveur ne connaît que le schéma.

**2. Champs facultatifs : quand le schéma oblige à inventer** — Trou
- La doc : ni la page Structured Output ni Output Converters ne traitent des champs facultatifs ou nullables ; le générateur de schéma n'y est même pas nommé.
- Matière en main : `@Schema(nullable = true)` ajoute `null` au type. À vérifier : `@Nullable` de JSpecify a-t-il le même effet ? La page Tools l'évoque pour les paramètres d'outils.

**3. Validation avec relance : combien d'essais, quel coût ?** — Trou
- La doc : le nombre d'essais est ambigu (« 3 relances » ou « jusqu'à 3 essais ») ; rien sur le coût, ni sur le bloc Markdown retiré ou non avant la validation.
- Matière en main : tes journaux montrent 4 réponses rejetées par appel, soit 1 appel et 3 relances, pour environ 4 fois les jetons. À revérifier en 2.1.

**4. Où part la requête ?** — À éclairer
- La doc décrit l'API fluide sans montrer que c'est la méthode terminale qui envoie la requête, ni que deux méthodes terminales donnent deux appels payés.
- Illustration : une animation de la chaîne `prompt()`, `call()`, puis la méthode terminale, avec le moment où la requête part.

**5. Le flux, morceau par morceau** — À éclairer
- La doc dit que `entity()` ne marche qu'avec `call()`, sans dire pourquoi.
- Illustration : les morceaux qui arrivent, et un JSON qui ne devient valide qu'au dernier.

**6. Les options d'appel remplacent, elles ne fusionnent pas** — Trou et piège
- La doc : avec `ChatModel`, les options passées à l'appel remplacent entièrement celles du modèle (`ChatClient`, lui, applique un delta). La température et le top-p sont nommés sans être expliqués ; la troncature par le nombre maximal de jetons n'est pas traitée.
- À mesurer : la même question 10 fois à température 0 puis 1 ; un plafond de jetons trop bas, et le JSON coupé qui en résulte.

**7. Des jetons aux euros** — Trou
- La doc compte les jetons, sans prix ni calcul de coût. L'usage en mode flux n'est pas traité. Dans un échange en plusieurs étapes (une boucle d'outils), l'usage natif du fournisseur n'est plus disponible une fois les jetons cumulés.
- À faire : le coût d'un appel avec `responseEntity` et une grille de prix ; la comparaison entre appel et flux.

**8. Un petit modèle local avec Spring AI** — Trou
- La doc (Ollama) : contexte par défaut de 2 048 jetons, sans dire ce qui arrive au-delà ; aucun délai pour une génération lente ; rien sur Docker ni sur les limites des petits modèles. Le tableau comparatif dit ce qu'un fournisseur prend en charge, pas avec quelle qualité.
- À mesurer : un prompt plus long que le contexte (que perd-on ?) ; le délai d'une longue génération ; l'API compatible OpenAI face à l'API native.

**9. Le prompt n'est pas une simple chaîne : rôles, templates, injection** — Trou pour l'injection
- La doc couvre les rôles et les délimiteurs des templates. Elle ne parle ni de l'injection de prompt ni des variables manquantes, et son rapport entre mots et jetons semble se contredire (à vérifier).
- À faire : montrer une injection dans un message utilisateur, puis ce que le rôle système protège ou non.

**10. Ce que chaque tour de conversation renvoie, et coûte** — À éclairer et trou
- La doc : le modèle est sans état, et la fenêtre par défaut garde 20 messages. La croissance du coût n'est pas chiffrée. `ChatMemory` est dépréciée en 2.1 au profit de la mémoire de session. Certains dépôts ignorent sans prévenir les messages d'outils. L'identifiant de session sert d'index, pas de frontière de sécurité.
- Illustration : la fenêtre qui glisse, avec le compteur de jetons à chaque tour.

**11. Les advisors comme une pile** — À éclairer
- La doc explique bien l'ordre, mais avec des images fixes. Elle ne dit rien sur le test d'un advisor ni sur le coût des advisors qui allongent le prompt.
- Illustration : la requête qui descend la pile, la réponse qui remonte. À faire : un advisor qui journalise le coût, avec ses tests.

**34. Tester la constance d'un agent à température 0** — Trou probable (à vérifier dans la doc d'évaluation)
- À température 0, rejouer la même question ne mesure rien : la variation vient de la formulation. Et une réponse stable n'est pas forcément juste.
- Matière en main : agent analyste, 13 questions en trois formulations (39 appels), 13 cas stables, deux biais systématiques vers `QUERY` (12 déc.).

**35. Raisonner avant de conclure : l'ordre des champs d'une sortie structurée** — Trou probable
- La décision suit le texte écrit avant elle ; une explication placée avant n'aide que si elle vérifie les critères de décision.
- Matière en main : 33/39 avec la décision d'abord, 31/39 avec l'explication d'abord, et une demande de suppression devenue requête (12 déc.).

## Outils et MCP (janvier)

**12. Le modèle invente les paramètres obligatoires** — À éclairer
- La doc prévient qu'un paramètre requis que le modèle ne peut pas déterminer sera inventé, sans montrer comment le constater. C'est la même cause que la piste 2.

**13. La boucle d'outils, aller-retour par aller-retour** — À éclairer
- La doc décrit la boucle. Elle ne dit pas combien d'allers-retours elle fait, et ne chiffre pas le coût des définitions d'outils renvoyées à chaque requête.
- À mesurer : requêtes et jetons avec 1, 5 puis 20 outils. Illustration : les allers-retours animés, avec les jetons cumulés.

**14. Des outils sûrs : lecture seule, idempotence, injection par les résultats** — Trou
- La doc ne traite ni l'injection par le résultat d'un outil, ni les outils en lecture seule, ni l'idempotence. Elle met seulement en garde contre les outils destructeurs placés par défaut, et contre les conflits de noms qui peuvent exécuter le mauvais outil.
- Matière à venir : l'agent analyste (lecture seule), puis le service client (actions).

**15. La confirmation humaine dans une vraie application web** — Trou (fonction nouvelle en 2.1)
- La doc décrit la pause et la reprise, sans exemple HTTP, sans délai d'expiration ni audit. Le framework n'authentifie pas celui qui approuve et n'empêche pas le rejeu.

**16. MCP ou `@Tool` : lequel choisir, et quand ?** — Trou
- Aucune page ne compare MCP et les outils locaux, ni `@Tool` et `@McpTool`, et le choix du transport n'est guidé nulle part.

**17. Sécuriser un serveur MCP** — Trou
- La page Sécurité est marquée « en cours » et repose sur un module communautaire. Elle ne parle ni de l'empoisonnement d'outils ni de l'injection par leurs descriptions. Le client auto-configuré partage une même session MCP entre tous les utilisateurs.

**18. Tester et déboguer un serveur MCP** — Trou
- Rien sur l'inspecteur MCP, ni sur un faux serveur pour les tests.

**19. Recherche d'outils : vérifier la promesse** — À vérifier
- La doc annonce 34 à 64 % de jetons économisés, d'après un billet externe ; elle ne donne aucun chiffre de précision. À mesurer sur un petit modèle.

## RAG (février)

**20. Taille des morceaux, topK et seuil : choisir sur mesure** — Trou
- La doc donne des valeurs d'exemple, sans méthode pour les choisir. Les seuils par défaut des filtres ont été réglés sur un seul jeu de données.

**21. Mesurer la récupération** — Trou
- La doc ne traite ni le rappel ni la précision : aucun moyen de savoir si le bon document a été retrouvé.

**22. Deux modèles d'embedding mélangés, des résultats faux mais plausibles** — À éclairer
- La doc prévient que rien ne vérifie quel modèle a produit un vecteur. À démontrer par l'expérience.

**23. Ce qu'un embedding ne voit pas** — Trou
- La doc ne parle ni des limites des embeddings (négation, nombres, identifiants exacts), ni du choix d'un modèle pour le français, ni de la recherche hybride (mots-clés et vecteurs).

**24. Garder l'index à jour** — Trou
- La doc ne traite ni les mises à jour, ni les suppressions, ni les doublons. Les enrichisseurs de métadonnées appellent un modèle par document, sans que le coût soit discuté.

**25. Des permissions par document** — Trou
- La doc ne montre qu'un filtrage par locataire.

**26. Choisir un index vectoriel dans PostgreSQL** — Trou dans la page générale
- La page Vector Databases ne compare pas les bases, ni les types d'index, ni les métriques de distance.

## Évaluer (mars et avril)

**27. Évaluer sans LLM juge : vérifications déterministes et SQL exécuté** — Trou
- La doc ne présente que l'évaluation par un modèle juge : pas de jeu de référence, pas d'intégration continue, rien sur une évaluation par exécution. C'est le cœur de l'agent analyste.

**28. Les biais du juge, mesurés** — Trou
- Le guide ne traite pas les biais de position et de verbosité. Il recommande une température nulle sans la régler dans son code, et sa boucle tourne une fois de plus que le réglage.

**29. Modèle de décision ou sortie structurée ?** — À vérifier
- La doc affirme que le modèle de décision est plus rapide et moins cher, sans aucune mesure. Comparaison possible sur une classification oui/non.

## Transverse

**30. Tester une application Spring AI sans appeler le modèle** — Trou
- La doc ne couvre que Testcontainers. Rien sur les doublures de `ChatModel`, l'enregistrement puis le rejeu des réponses, le test d'un advisor ou d'un outil, ni le coût des tests en intégration continue.

**31. Voir ce que fait l'agent : traces et coûts** — Trou
- La doc liste les métriques et leurs noms, sans aucune configuration de Prometheus, Grafana ou Zipkin, sans tableau de coût, et sans expliquer comment s'imbriquent les traces d'une boucle d'agent.

**32. Workflow ou agent : quand ne pas construire d'agent ?** — À éclairer
- La page reprend l'article d'Anthropic, sans les modes de panne (boucles, erreurs qui s'accumulent) ni l'évaluation des agents.

**33. Les techniques de prompt, mesurées** — Trou
- Le guide ne montre aucune sortie de modèle et ne compare aucune technique avant et après.

## Référence : le cours officiel de Spring Academy
Relevé le 12 décembre 2026 : [Spring AI Introduction](https://spring.academy/courses/spring-ai-intro), par Timo Salm (Broadcom). Gratuit, avec une inscription par adresse professionnelle ou scolaire. Niveau débutant, 26 leçons, environ 8 h.
- **Format** : à chaque section, un article puis un lab ; un seul fil rouge, un assistant de support construit pas à pas, avec le code final téléchargeable.
- **Plan** : fondamentaux (`ChatModel`, `ChatClient`, advisors et mémoire) ; RAG et appel d'outils ; tests (évaluateurs `RelevancyEvaluator`, `FactCheckingEvaluator`) et observabilité (Micrometer, jetons, coût) ; MCP (client, serveur avec `@McpTool`, sécurisé par OAuth 2.0) ; agents (motifs de workflow, recherche d'outils, A2A).
- **Ce qu'on en tire** : le format « article puis atelier sur un fil rouge unique » est celui de tes ateliers. L'introduction en largeur est couverte gratuitement par l'éditeur, et par de nombreux cours Udemy ; ta place est dans la profondeur mesurée (ce que révèlent les tests, les pannes, les coûts).
- Avant d'écrire les pistes 27, 30 (tests) et 31 (observabilité), lire ce que ses leçons couvrent déjà.

## Pages lues
- Bases : [Concepts](https://docs.spring.io/spring-ai/reference/concepts.html), [Chat Client](https://docs.spring.io/spring-ai/reference/api/chatclient.html), [Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html), [Recursive Advisors](https://docs.spring.io/spring-ai/reference/api/advisors-recursive.html), [Prompts](https://docs.spring.io/spring-ai/reference/api/prompt.html), [Chat Response Metadata](https://docs.spring.io/spring-ai/reference/api/usage-handling.html), [Chat Model](https://docs.spring.io/spring-ai/reference/api/chatmodel.html), [Comparatif](https://docs.spring.io/spring-ai/reference/api/chat/comparison.html), [Ollama](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html)
- Sortie structurée : [vue d'ensemble](https://docs.spring.io/spring-ai/reference/api/structured-output.html), [validation](https://docs.spring.io/spring-ai/reference/api/structured-output/validation.html), [sortie native](https://docs.spring.io/spring-ai/reference/api/structured-output/native.html), [convertisseurs](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html)
- Mémoire : [Chat Memory](https://docs.spring.io/spring-ai/reference/api/chat-memory.html), [Session : concepts](https://docs.spring.io/spring-ai/reference/api/session/concepts.html)
- Outils et MCP : [Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html), [confirmation](https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html), [recherche d'outils](https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html), [MCP](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html), [client MCP](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html), [annotations MCP](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-overview.html), [sécurité MCP](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-security.html), [guide MCP](https://docs.spring.io/spring-ai/reference/guides/getting-started-mcp.html)
- RAG : [RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html), [ETL](https://docs.spring.io/spring-ai/reference/api/etl-pipeline.html), [Embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings.html), [Vector Databases](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)
- Évaluation et transverse : [Model Evaluation](https://docs.spring.io/spring-ai/reference/api/testing.html), [LLM juge](https://docs.spring.io/spring-ai/reference/guides/llm-as-judge.html), [Decision Models](https://docs.spring.io/spring-ai/reference/api/decision.html), [Observability](https://docs.spring.io/spring-ai/reference/observability/index.html), [Testcontainers](https://docs.spring.io/spring-ai/reference/api/testcontainers.html), [Effective Agents](https://docs.spring.io/spring-ai/reference/api/effective-agents.html), [Prompt Engineering Patterns](https://docs.spring.io/spring-ai/reference/api/chat/prompt-engineering-patterns.html)
