# Appeler un LLM depuis Spring — cadrage

Validé le 24 novembre 2026. Spring AI 2.0.1 dans le projet ; la documentation en ligne est en 2.1.

## Les notions
1. **Les couches** : `ChatModel` (le client d'un fournisseur) et `ChatClient` (l'API fluide) ; création auto-configurée ou à la main ; plusieurs modèles.
2. **La requête** : messages système et utilisateur, templates de prompt, options du modèle (modèle, température, nombre maximal de jetons).
3. **La réponse** : texte, `ChatResponse` (jetons, raison de fin), objet typé.
4. **La sortie structurée** : convertisseurs, schéma JSON, sortie native du fournisseur, validation avec nouvelle tentative.
5. **Le flux** : `stream()`.
6. **Réglages par défaut, advisors et mémoire** : réglages par défaut du client, journalisation par un advisor, mémoire de conversation.

Hors sujet : outils et MCP (janvier), RAG (février), évaluation (mars).

## Les sources, une séance du mardi chacune
- **24 nov.** : [Chat Client API](https://docs.spring.io/spring-ai/reference/api/chatclient.html), de « Creating a ChatClient » à « stream() return values ».
- **1er déc.** : [Output Converters](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html), [Provider-Native Structured Output](https://docs.spring.io/spring-ai/reference/api/structured-output/native.html), [Chat Model API](https://docs.spring.io/spring-ai/reference/api/chatmodel.html).
- **8 déc.** : fin de la page ChatClient (« Using Defaults », « Mutating », « Advisors » sans Tool Calling, « Chat Memory ») ; pages [Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html) et [Chat Memory](https://docs.spring.io/spring-ai/reference/api/chat-memory.html).

## L'épreuve finale
90 minutes, projet vide, sans IA, documentation officielle permise. Un service reçoit le texte libre d'une réclamation client et renvoie un record typé et validé. Il doit aussi :
- construire son prompt système à partir d'un template paramétré ;
- journaliser les jetons de chaque appel sans payer deux requêtes ;
- proposer une variante en flux ;
- répondre à une question de suivi qui se souvient de la réclamation.

## Les dates
- Épreuve réussie au 31 décembre au plus tard (visée : mi-décembre).
- Sujet acquis à la reprise à 30 jours réussie, vers la mi-janvier.
