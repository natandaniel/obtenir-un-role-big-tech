# Appeler un LLM depuis Spring — notes

## N1. Qui envoie la requête
- `prompt()` et `user(…)` construisent la requête. `call()` choisit le mode synchrone (`stream()` : le flux). Ni l'un ni l'autre n'envoie rien.
- C'est la **méthode terminale** qui envoie la requête : `content()`, `chatResponse()`, `entity()`, `responseEntity()`.
- Conséquence : deux méthodes terminales sur le même `call()` = deux requêtes, deux réponses différentes, payées deux fois.

## N2. Comment `entity()` obtient un objet Java
- Le modèle ne connaît pas la classe. À l'aller, un convertisseur (`BeanOutputConverter`) en tire un schéma JSON et l'ajoute au prompt comme **consigne de format** (`getFormat()` : le texte ajouté ; `getJsonSchema()` : le schéma).
- Au retour, il nettoie la réponse (il retire notamment le bloc de code Markdown qui entoure souvent le JSON), puis la désérialise en objet.
- Point faible : une consigne n'est pas une contrainte. Le modèle peut ne pas la respecter.

## N3. Les deux réglages de fiabilité d'`entity()`
| Réglage | Quand il agit | Ce qu'il fait | Coût, limite |
|---|---|---|---|
| Validation contre le schéma | Après la réponse | Vérifie la réponse ; en cas d'échec, ajoute l'erreur au prompt et relance (3 fois par défaut) | Chaque relance est une requête payée ; incompatible avec le flux |
| Sortie native du fournisseur (`useProviderStructuredOutput()`) | Pendant la génération | Le schéma part dans un paramètre dédié de l'API ; le fournisseur interdit au modèle, à chaque pas, ce qui sortirait du schéma | Désactivé par défaut : prise en charge variable selon le modèle et le fournisseur (N17) |

Aucun des deux ne garantit que les **valeurs** sont justes : une valeur inventée peut être parfaitement conforme au schéma.

## N4. Un objet typé et ses jetons, en une seule requête
- `responseEntity(MonType.class)` renvoie à la fois la `ChatResponse` (métadonnées, jetons) et l'objet typé.
- `entity()` puis `chatResponse()` sur le même `call()` donnerait deux requêtes (N1).

## N5. Les templates de prompt
- Par défaut, les paramètres sont délimités par des accolades : `{param}`.
- Un texte qui contient déjà des accolades (un exemple de JSON, un schéma) est pris pour des expressions à remplacer : le rendu échoue **avant l'envoi**.
- Parades : changer la paire de délimiteurs (ouverture et fermeture, par exemple `<` et `>`) sur le moteur de rendu ; ou, sans aucun paramètre, un moteur qui ne remplace rien.

## N6. Le flux
- La requête reste une requête HTTP ; le fournisseur renvoie la réponse en morceaux, au fil de la génération.
- `stream()` puis `content()` donne un `Flux<String>`, `chatResponse()` un `Flux<ChatResponse>`.
- Aucun morceau seul n'est un JSON valide : pas d'`entity()` sur un flux. Pour un objet, rassembler tout le flux puis convertir soi-même ; la validation avec relance n'y est pas possible.

## N7. Lire une erreur d'appel
- Exception d'entrée-sortie, sans code HTTP : la requête n'a reçu **aucune réponse**. Vérifier d'abord que le serveur tourne et que l'adresse est la bonne, avant de soupçonner son code.
- Exception avec un code HTTP : le serveur a répondu et refusé ; lire son message.
- Afficher le type de l'exception et sa cause racine, pas seulement `getMessage()`.

## N8. Erreur bruyante, erreur silencieuse
- Sans contrainte, le modèle exprime l'absence comme il peut (« INCONNU », « de suite ») : mauvais format, **exception**. L'erreur se voit.
- Sous contrainte, s'il ne peut pas dire « absent », il remplit : valeur valide mais **fausse**, aucune exception. L'erreur passe dans le système sans prévenir.
- Zéro exception ne veut pas dire zéro erreur. Mesurer aussi la justesse des valeurs, pas seulement les échecs.

## N9. Le schéma décide de ce que le modèle peut dire
- Deux verrous distincts : `required` oblige la **clé** à être présente ; le `type` dit quelles **valeurs** elle accepte (`"string"` exclut `null`).
- Pour qu'un champ facultatif puisse dire « absent » : garder la clé, élargir le type, `"type": ["string", "null"]`.
- Côté Java, le schéma vient du générateur victools ; `@Schema(nullable = true)` (Swagger) ajoute `null` au type. La documentation de Spring AI n'en parle pas : vérifier en affichant le schéma.
- Une date relative (« de suite », « début mars ») n'est pas une absence : sans la date du jour, le modèle l'invente.

## N10. Ce que le kata a montré (petit modèle local, 24 et 25 nov.)
- **Un appel pour une liste** : une seule valeur fausse fait échouer toute la liste. Mesurer élément par élément.
- **A** (consigne seule) : 2 annonces sur 10 converties, toutes deux justes ; les 8 autres en exception sur la date. Environ 515 jetons par appel.
- **B** (validation) : en 2.0.1, le validateur ne retire pas le bloc Markdown que le convertisseur retire ; il rejette donc chaque réponse quatre fois. Environ 4 fois le coût de A, pour le même résultat. À vérifier en 2.1.
- **C** (sortie native, schéma tout requis, sans `null`) : 10 sur 10 converties, environ 125 jetons par appel, mais des valeurs inventées partout (dates absurdes, y compris les deux dates explicites que A lisait bien ; surface, loyer, type de bail).
- **C avec `null` autorisé** : surface et loyer absents rendus `null` ; la date relative « de suite » reste inventée.

## N11. Le modèle interprète, le code calcule
- Le modèle comprend le langage (« dispo de suite », « début mars ») ; il produit mal une valeur exacte (une date bien formée, un calcul d'année).
- Partage : le modèle renvoie une description (le cas, et des morceaux facultatifs) ; le code calcule la valeur finale, de façon déterministe, et refuse par une exception une description incomplète.
- La date du jour se passe en paramètre de la méthode de calcul : la règle devient testable sans modèle, quel que soit le jour d'exécution.
- Le type échangé avec le modèle n'est pas forcément celui du domaine : un format plat (une énumération du cas et des champs facultatifs) est plus simple pour le modèle qu'une hiérarchie scellée. La conversion vers le domaine se fait en Java.

## N12. L'ordre des champs compte
- Le modèle écrit sa réponse de gauche à droite, et la contrainte native suit l'ordre des propriétés du schéma.
- Le générateur trie les propriétés par ordre alphabétique : un champ de décision (`type`) peut arriver après les détails qui en dépendent.
- Mettre la décision d'abord, puis les détails : `@JsonPropertyOrder` sur le record, à vérifier dans le schéma affiché.

## N13. En sortie native, le modèle ne voit pas le schéma
- Avec Ollama, le schéma sert seulement à contraindre la génération ; il n'apparaît pas dans le prompt. Le modèle découvre les champs au moment où il doit les écrire.
- La documentation d'Ollama recommande d'ajouter aussi le schéma en texte dans le prompt. Constaté le 28 nov. : le mois est alors rempli, mais le type se dégrade, et le coût fait plus que doubler.

## N14. Une exécution ne prouve rien
- Avec un modèle qui ne répond pas deux fois pareil, un écart d'une ou deux réponses sur dix peut venir du hasard.
- Pour comparer deux variantes : les réponses attendues écrites d'avance, plusieurs exécutions par variante, un score moyen et sa dispersion.

## N15. Ce qui passe par `ChatModel`
- `ChatModel` reçoit un **`Prompt`** : la liste des messages (système, utilisateur…, appelés « instructions » : `getInstructions()`) et les **`ChatOptions`** (modèle, température, nombre maximal de jetons).
- Il renvoie une **`ChatResponse`** : une liste de `Generation`, chacune avec le message du modèle (`AssistantMessage`) et ses métadonnées (`ChatGenerationMetadata` : la raison de fin) ; plus les métadonnées de l'appel (`ChatResponseMetadata` : jetons consommés, modèle, identifiant).
- `ChatModel` ne connaît pas la classe cible : il transporte du texte. C'est `ChatClient` qui, dans `entity()`, fait intervenir le convertisseur, à l'aller (consigne de format ajoutée au message utilisateur) et au retour (désérialisation). Les métadonnées décrivent l'appel, elles ne convertissent rien.

## N16. Une liste typée : l'effacement de type
- Pour une liste : `entity(new ParameterizedTypeReference<List<Ma>>() {})`.
- `List.class` ne suffit pas. En Java, les paramètres génériques sont **effacés** à la compilation : à l'exécution, `List<Ma>` n'est qu'un `List`, et `List<Ma>.class` n'existe pas.
- Sans `Ma`, deux pertes : à l'aller, le schéma dit seulement « un tableau », sans les champs ; au retour, Jackson produit des `LinkedHashMap`, sans aucune erreur.
- Les accolades `{}` créent une **sous-classe anonyme**. Une sous-classe garde dans sa signature le type exact de sa classe mère, `ParameterizedTypeReference<List<Ma>>` ; Spring le relit par réflexion (`getGenericSuperclass()`). C'est le seul moyen de faire passer un type générique complet à l'exécution.
- Pour un type non générique (`Annonce`), `Annonce.class` suffit : `ParameterizedTypeReference` n'apporte rien.

## N17. Sortie native : qui la prend en charge, et sinon ?
- Fournisseurs cités : OpenAI, Anthropic, Google (Gemini), Mistral, Ollama (selon le modèle) et Qxotic jinfer (tous ses modèles : le schéma devient une grammaire appliquée à chaque jeton). Pour chacun, seulement à partir de certains modèles.
- Deux cas d'échec qui ne se ressemblent pas :
  - **Le fournisseur ne la prend pas en charge** (ses options n'implémentent pas `StructuredOutputChatOptions`) : le réglage est **ignoré sans prévenir**, et l'appel repart sur la consigne de format dans le prompt. Rien ne signale qu'on n'a pas la contrainte.
  - **Le modèle ne la prend pas en charge** (fournisseur compatible, modèle trop ancien) : la requête est **rejetée** par l'API.
- Piège : OpenAI refuse un tableau à la racine. `List<T>` en sortie native donne une erreur d'API. Parade : envelopper la liste dans un record.
- Conséquence : après avoir activé la sortie native, vérifier qu'elle est réellement appliquée (requête journalisée), pas seulement que l'appel réussit (N18).

## N18. Vérifier que la sortie native est appliquée (kata 5, 1er déc.)
- **Voir la requête réellement envoyée** : journaliser le corps HTTP, au niveau du client HTTP, et non le `Prompt` construit par Spring AI.
- Spring AI 2.0, module OpenAI : il s'appuie sur le SDK officiel d'OpenAI, dont le transport est OkHttp, pas le `RestClient` de Spring. Un `RestClientCustomizer` ne voit donc rien. Le bon point d'entrée est un bean `OpenAiHttpClientBuilderCustomizer` qui ajoute un intercepteur OkHttp (`builder.interceptor(...)`).
- **Un intercepteur** voit passer chaque requête : `chain.request()` donne la requête qui va partir, `chain.proceed(requete)` l'envoie et renvoie la réponse. Sans `proceed`, rien ne part.
- **Où est le schéma** (API OpenAI, constaté avec Ollama) :
  - consigne seule : à la fin du texte du message `user`, après l'entrée ; hors de `messages`, seulement `model` ;
  - sortie native : le message `user` ne contient que l'entrée ; le schéma part dans la clé de premier niveau `response_format` (`"type": "json_schema"`, `"strict": true`).
- Un paramètre d'une API JSON est dans le **corps**, pas dans un en-tête. Les en-têtes décrivent le message (type de contenu, authentification, taille).
- **Le journal prouve l'envoi, pas l'application.** Preuve de l'application : le modèle n'a lu aucun nom de champ, et sa réponse reprend exactement `surfaceM2`, `disponibleLe` et une valeur de l'énumération. Il ne pouvait pas les deviner : seule la contrainte du serveur l'explique.
- Méthode : pour prouver qu'un mécanisme agit, chercher un résultat **impossible sans lui**.

## N19. `List.class` en pratique (kata 5, 1er déc.)
- Schéma envoyé : `"type": "array", "items": {}`, un tableau d'éléments quelconques.
- Le modèle choisit lui-même ses clés (`localisation` au lieu de `ville`, `prix`, `etat`…) et peut en changer d'une exécution à l'autre.
- Retour : des `LinkedHashMap`, sans erreur. Un `get("ville")` renvoie `null`, **sans exception**. L'erreur n'éclate que plus loin, là où la valeur sert (un `NullPointerException` loin de sa cause), ou jamais (un `null` enregistré en base).
- Avec `ParameterizedTypeReference<List<Logement>>` : `items` décrit l'objet et ses champs requis ; les éléments reviennent en `Logement`, et une réponse non conforme échoue **tout de suite**, à la conversion.

## N20. Un message système paramétré (kata 6, 2 déc.)
- `system(spec -> spec.text(MODELE).param("dateDuJour", …).param("ville", …))` ; même chose pour `user`. Le rendu a lieu avant l'envoi.
- Le moteur (StringTemplate) analyse **tout** le texte avant de remplacer : toute paire de délimiteurs est une expression. `{dateDuJour}` est valide ; un objet JSON `{"ville": …}` ne l'est pas.
- Symptôme : aucune requête ne part ; le journal de `StTemplateRenderer` donne la position (`4:29` : ligne et colonne du template) ; l'exception ne dit que « The template string is not valid. ».
- Parade : `.templateRenderer(StTemplateRenderer.builder().startDelimiterToken('<').endDelimiterToken('>').build())`. Les nouveaux délimiteurs ne doivent apparaître nulle part ailleurs dans le prompt (« loyer < 900 », HTML, génériques).
- Une date passée au modèle : en ISO (`LocalDate.toString()`). `02/12/2026` se lit aussi 12 février.

## N21. Un exemple dans le prompt transmet ses valeurs
- Un exemple montre une forme, mais aussi des valeurs. Quand l'entrée ne dit rien sur un champ, le modèle recopie la valeur de l'exemple.
- Preuve (kata 6) : exemple `"typeBail": "MEUBLE"` → réponse `MEUBLE` ; exemple changé en `COLOCATION` → réponse `COLOCATION` pour un studio de 22 m². Résultat impossible sans l'exemple.
- Pour une preuve de cause : changer la valeur (le résultat **suit**), plutôt que la retirer (le résultat disparaît, mais le prompt a changé autrement aussi).
- Avec un schéma, l'exemple de forme est inutile. Un exemple sert à ce que le schéma n'exprime pas (une règle d'interprétation), avec des valeurs qui ne peuvent pas fuiter (`INCONNU`, `null`) ou plusieurs exemples variés.

## N22. La température, et qui la décide
- Le modèle écrit un jeton à la fois : il calcule une probabilité pour chaque jeton suivant possible, puis **tire au sort**. La température déforme ces probabilités avant le tirage : basse (vers 0), le plus probable écrase les autres, réponses quasi identiques ; haute (1 et plus), réponses variées, plus souvent fausses.
- `top_k` : ne garder que les k jetons les plus probables ; `top_p` : le plus petit groupe qui cumule p de probabilité.
- **Une option absente de la requête est décidée par le serveur.** Sans `temperature` dans le corps, Ollama applique celle du modèle (`ollama show gemma3:4b --parameters` : 1). Spring ne décide rien de ce qu'il n'envoie pas. Changer de serveur ou de version du modèle change le comportement sans changer le code.
- Par appel : `.options(ChatOptions.builder().temperature(0.0).maxTokens(…))`, options portables ; la clé part dans le corps (`temperature`, `max_tokens`).
- **Température 0 : stable, pas juste.** Kata 6 : même erreur trois fois de suite ; les erreurs bruyantes deviennent silencieuses (date perdue en `null`, bail recopié de l'exemple). Et un seul mot changé dans le prompt change toute la réponse, y compris des champs sans rapport.

## N23. Réponse coupée par `maxTokens`
- Le corps de la réponse le dit : `"finish_reason": "length"`, `completion_tokens` égal à la limite, `content` coupé au milieu.
- L'exception ne le dit pas. Kata 6 : « Unexpected character ('`') » : sans bloc Markdown fermant, le convertisseur ne retire pas l'ouvrant, et Jackson bute sur le premier caractère. Rien sur la limite de jetons.
- Diagnostic : lire la raison de fin (`finish_reason`, dans Spring AI `ChatGenerationMetadata.getFinishReason()`) avant de soupçonner le format. `responseEntity` échoue avant qu'on puisse la lire.
- Pour lire la réponse malgré l'exception : journaliser aussi le corps de la réponse HTTP (`response.peekBody(n)` dans l'intercepteur OkHttp : une copie, le corps reste intact pour Spring AI).

## N24. Ce que voit un advisor (lecture du 8 déc.)
- Un advisor se place entre `ChatClient` et `ChatModel`, dans une chaîne.
- **À l'aller**, il reçoit une `ChatClientRequest` : le `Prompt` (messages et options) et un **contexte**, une table clé-valeur.
- **Au retour**, il reçoit une `ChatClientResponse` : une enveloppe de la `ChatResponse` (réponse du modèle, métadonnées, jetons) et le même contexte.
- Ordre : `getOrder()` le plus petit passe en premier à l'aller et en dernier au retour. Les appels sont imbriqués : un advisor appelle la suite de la chaîne et ne récupère la main qu'une fois la réponse revenue (comme un filtre de servlet).
- Jetons : `chatClientResponse.chatResponse().getMetadata().getUsage()`. L'advisor lit une réponse déjà reçue : aucune requête de plus (contrairement à deux méthodes terminales sur le même `call()`, N1).
- Le contexte circule d'un advisor à l'autre et ne part jamais vers le modèle : on y dépose une information à l'aller pour la relire au retour (la mémoire de conversation y trouve l'identifiant de la conversation).

## N25. Les réglages par défaut du client (kata 7, 8 déc.)
- Ce qui ne change pas d'un appel à l'autre se règle une fois, sur le builder, avant `build()` : `defaultSystem(…)`, `defaultTemplateRenderer(…)`, `defaultOptions(…)`, `defaultAdvisors(…)`. Chaque appel ne porte plus que ce qui lui est propre (l'entrée, la date du jour).
- Une valeur qui change avec le temps (la date du jour) ne va jamais dans un réglage par défaut : elle serait figée au démarrage du service. Le **texte** du template, lui, peut y aller ; la valeur passe en paramètre à chaque appel.
- Une valeur fixe (la ville) : paramètre avec valeur par défaut, `defaultSystem(s -> s.text(MODELE).param("ville", "Rennes"))`, plutôt qu'écrite en dur dans le texte, qui reste ainsi réutilisable.
- **L'appel complète les réglages par défaut, il ne les remplace pas.** `prompt()` part d'une copie des réglages ; `.system(s -> s.param("dateDuJour", …))` sans `text(…)` garde le texte par défaut et ajoute le paramètre. Le template n'est rendu qu'à l'envoi, une fois tout fusionné (constaté dans la requête HTTP).
- Une option de test oubliée en réglage par défaut (`maxTokens(20)` du kata 6) casserait chaque appel du client.

## N26. Un advisor qui journalise les jetons (kata 7, 8 déc.)
- `implements CallAdvisor` (appel non streamé ; `StreamAdvisor` pour le flux) : `getName()`, `getOrder()`, `adviseCall(ChatClientRequest, CallAdvisorChain)`.
- Dans `adviseCall`, la ligne `chain.nextCall(request)` sépare l'avant (la requête) de l'après (la réponse). Puis `return` de la réponse, sinon l'appelant ne reçoit rien.
- Jetons : `response.chatResponse().getMetadata().getUsage()` (`getPromptTokens()`, `getCompletionTokens()`, `getTotalTokens()`). `chatResponse()` et `getUsage()` peuvent être `null` : un advisor de journalisation teste le `null`, il ne doit jamais faire échouer l'appel qu'il observe.
- Journal : `getUserMessage().getText()` (le texte seul ; `toString()` donne tout l'objet) ; SLF4J avec marqueurs `{}`, pas de concaténation.
- **Ce que l'advisor ne voit pas** : la consigne de format JSON de `responseEntity(…)` n'est pas dans le message utilisateur qu'il lit. `responseEntity` la dépose dans le **contexte** de la requête ; le dernier maillon de la chaîne, l'advisor interne qui appelle le `ChatModel` (ordre le plus bas possible, donc toujours dernier), la colle au message juste avant l'envoi.
- Conséquence : un advisor voit le prompt avant les derniers ajouts de Spring AI. Les jetons, eux, sont exacts : ils viennent de la réponse du fournisseur (448 jetons de prompt, consigne comprise, comme dans la requête HTTP). Pour le texte réellement envoyé : le journal HTTP.

## N27. L'ordre des advisors (fin du kata 7 et kata 8, 9 déc.)
- `getOrder()` seul décide de l'ordre : du plus petit au plus grand à l'aller, en sens inverse au retour (une pile). L'ordre d'écriture dans `defaultAdvisors(a, b)` ne compte pas.
- `Ordered.HIGHEST_PRECEDENCE` : passe le premier à l'aller, le dernier au retour. `Ordered.LOWEST_PRECEDENCE` : l'inverse.
- Aucun advisor, même placé juste avant le dernier maillon (`LOWEST_PRECEDENCE - 1`), ne voit la consigne de format : le dernier maillon l'ajoute au moment même d'appeler le modèle (vérifié le 9 déc.).
- Un advisor voit la requête telle que l'ont laissée les advisors d'ordre plus petit. L'advisor de mémoire a un ordre plus petit que `0` : un advisor d'ordre `0` voit déjà l'historique. Pour ne voir que le message du tour : `Ordered.HIGHEST_PRECEDENCE`.

## N28. La mémoire de conversation (kata 8, 9 déc.)
- Le modèle est sans état : chaque requête HTTP est traitée seule. Pour un suivi, l'application renvoie tout le fil, dans l'ordre : `system`, puis `user`, `assistant`, `user`…
- Trois rôles : `system` (les consignes du développeur), `user` (ce qu'écrit l'utilisateur), `assistant` (ce qu'a répondu le modèle, renvoyé avec ce rôle).
- Spring AI : un `ChatMemory` stocke les messages par conversation ; `MessageChatMemoryAdvisor` ajoute l'historique au prompt avant l'appel et enregistre la question et la réponse après. Spring Boot fournit un `ChatMemory` par défaut : en mémoire, fenêtre des 20 derniers messages.
- `MessageChatMemoryAdvisor.builder(chatMemory).build()` dans les réglages par défaut ; à chaque appel, `.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, id))`. Sans identifiant : `IllegalArgumentException`, il n'y a pas d'identifiant par défaut. Un identifiant est un texte, mis en constante.
- Le coût : tout le fil est repayé à chaque tour (1 082 jetons de prompt au deuxième tour, à cause d'une longue première réponse).
- Déduction à vérifier : la consigne de format de `responseEntity` ne s'accumule pas dans l'historique (l'advisor de mémoire passe avant le dernier maillon), mais une réponse JSON du modèle y reste telle quelle.
- En 2.1, `MessageChatMemoryAdvisor` et `ChatMemory` sont dépréciés au profit des advisors de session ; le principe reste le même.

## N29. Ce que la sortie native garantit (agent analyste, 12 déc.)
- Le serveur ne connaît que le schéma. À chaque pas, il interdit tout jeton qui rendrait la réponse non conforme : syntaxe JSON (un `;` à la place d'une virgule), clé inconnue, valeur hors `enum`.
- Il ne choisit jamais entre deux valeurs permises : une décision fausse mais présente dans l'`enum` passe. **La forme est garantie, jamais le fond.**
- Exception pour la forme : une réponse coupée par la limite de jetons (`finish_reason: "length"`) reste un JSON inachevé.
- En passant à la sortie native, le texte lu change aussi : la consigne de format quitte le message `user`. Une décision qui change viendrait de ce texte, pas de la contrainte. Deux variables à la fois : n'attribuer l'effet à aucune sans l'isoler.

## N30. Mesurer la constance à température 0
- À température 0, la même entrée redonne (presque) la même sortie : plusieurs passages ne mesurent rien.
- En production, la variation vient de la **formulation**. Le test donne plusieurs formulations de chaque question, avec la même réponse attendue, et regarde si la décision tient.
- Une reformulation garde ce qui fixe la réponse attendue. Piège : « classés par A, puis par B » est la tournure d'un tri secondaire ; elle tranche une ambiguïté sans qu'on le voie.
- Une décision bascule quand deux valeurs sont au coude à coude (55/45 : un petit déplacement suffit), pas quand l'une l'emporte de loin (95/5).
- **Stable ne veut pas dire juste** : un biais systématique est parfaitement constant (agent analyste : `QUERY` trois fois sur trois aux deux cas frontières).

## N31. Raisonner avant de conclure : l'ordre des champs
- Chaque jeton écrit fait partie du texte relu pour choisir le suivant. Un champ écrit avant la décision l'influence ; un champ écrit après la justifie.
- Décision d'abord : l'explication rationalise le choix déjà fait (« un visiteur est quelqu'un qui a commandé »).
- Explication d'abord : la décision suit bien le texte, mais n'est juste que si ce texte **vérifie les critères** de décision. Une explication qui commence le plan de calcul mène à `QUERY` : une demande de suppression est devenue une requête (31/39 contre 33/39).
- Pour forcer l'ordre : `@JsonPropertyOrder` (N12), vérifié dans `response_format`.

## Les questions qui ont guidé les séances
1. De la création du client à l'objet typé : que se passe-t-il à chaque étape, et quand la requête part-elle ?
2. Deux `content()` sur le même `call()` donnent deux textes différents : qu'en déduire sur le rôle de `call()` ?
3. Le modèle ne connaît pas ma classe : que fait `entity()` à la requête, puis à la réponse ?
4. Rien n'oblige le modèle à respecter une consigne : quels réglages contre ce risque, et en quoi diffèrent-ils ?
5. Où placer le schéma pour qu'il contraigne la génération au lieu de seulement la guider ?
6. Comment obtenir l'objet typé et le nombre de jetons sans payer deux requêtes ?
7. Quels délimiteurs par défaut, et que se passe-t-il si le prompt les contient déjà ?
8. Que renvoie `stream()`, et pourquoi pas d'objet typé direct ?
9. Une exception d'entrée-sortie sans code HTTP : où chercher d'abord ?
10. Une valeur renvoyée : combien d'erreurs contient-elle, et lesquelles une validation peut-elle voir ?
11. Deux composants lisent la même réponse et ne réagissent pas pareil : que fait l'un que l'autre ne fait pas ?
12. Une variante ne lève jamais d'exception : ses valeurs sont-elles justes là où l'autre réussissait ?
13. Pourquoi le modèle invente-t-il sous contrainte ? Que lui permet ou lui interdit le schéma quand l'information manque ?
14. Quel schéma attend-on (le résultat), avant de chercher l'annotation qui le produit (le moyen) ?
15. « Dispo de suite » : une information à traduire, ou une absence ? Qu'en fera celui qui lit les données ?
16. Une règle de calcul : qui doit l'appliquer, le modèle ou le code ? Que change chaque choix ?
17. Un ensemble fermé de cas qui ne portent pas les mêmes données : quelle construction Java, et quel format pour le modèle ?
18. Dans quel ordre le modèle écrit-il les champs, et que sait-il au moment d'écrire chacun ?
19. Que lit le modèle du schéma avant de commencer sa réponse ?
20. Une seule exécution par variante suffit-elle pour conclure ? Que faudrait-il ?
21. Quand `ChatClient` appelle `ChatModel`, quel objet celui-ci reçoit-il, que contient-il, et que renvoie-t-il ?
22. Qui transforme la réponse du modèle en objet Java : `ChatModel`, les métadonnées ou `ChatClient` ?
23. Pour obtenir une `List<Ma>`, que passer à `entity()`, et pourquoi `List.class` ne suffit-il pas ?
24. Sortie native activée sur un fournisseur ou un modèle qui ne la prend pas en charge : erreur, ou silence ?
25. Comment voir le corps HTTP réellement envoyé au fournisseur, et pas le `Prompt` construit par Spring AI ?
26. Avant de lancer : où doit se trouver le schéma dans la requête, avec la consigne seule, puis avec la sortie native ?
27. La requête contient la contrainte : est-ce la preuve qu'elle a été appliquée ? Quel résultat serait impossible sans elle ?
28. Avec `List.class`, que contient le schéma envoyé, que renvoie Jackson, et que se passe-t-il quand le code lit un champ ?
29. Un exemple JSON dans le template : que se passe-t-il, à quel moment, avec quel symptôme ?
30. Comment garder un exemple JSON et des paramètres dans le même template ?
31. Une option absente de la requête : qui décide de sa valeur ?
32. À température 0, l'erreur disparaît-elle, ou change-t-elle de nature ?
33. D'où vient une valeur que l'entrée ne contient pas ? Quelle modification prouverait sa source ?
34. `maxTokens` trop bas : que disent le corps de la réponse et l'exception, et lequel faut-il croire ?
35. Que reçoit un advisor à l'aller, puis au retour, et qu'est-ce qui circule entre les advisors sans partir vers le modèle ?
36. Un service tourne des semaines sans redémarrer : quels éléments d'un appel vont dans les réglages par défaut du client, lesquels restent dans chaque appel ?
37. L'appel passe un paramètre du message système sans son texte : le texte par défaut est-il gardé, remplacé, ou le rendu échoue-t-il ?
38. Dans `adviseCall`, quelle ligne sépare ce que l'advisor voit avant l'appel de ce qu'il voit après ?
39. La consigne de format est dans la requête HTTP, mais pas dans le message lu par l'advisor : qui l'ajoute, quand, et d'où la tient-il ?
40. Un advisor placé juste avant le dernier maillon voit-il la consigne de format ? Pourquoi ?
41. Le modèle se souvient-il d'un appel à l'autre ? Que doit contenir la requête d'un deuxième tour, dans quel ordre, avec quels rôles ?
42. Deux advisors : qui décide de leur ordre, l'ordre d'écriture ou `getOrder()` ? Que voit chacun ?
43. Quel ordre donner à un advisor pour qu'il ne voie que le message du tour, sans l'historique ?
44. La sortie native peut-elle corriger une décision fausse ? Que connaît le serveur ?
45. Deux choses changent à la fois et le résultat s'améliore : qu'est-ce que cela prouve ?
46. À température 0, que mesurent plusieurs passages ? D'où vient la variation en production ?
47. Quels cas changent de décision d'une formulation à l'autre ?
48. Un champ écrit avant la décision l'influence-t-il ou la justifie-t-il ? À quelle condition aide-t-il ?

## Matière pour un article
- La documentation dit comment activer la sortie native, pas ce qu'elle coûte : erreurs silencieuses et valeurs inventées si le schéma n'admet pas `null`.
- Rien dans la documentation de Spring AI sur les champs facultatifs du schéma.
- Validation et convertisseur qui ne lisent pas la même réponse (2.0.1).
- L'ordre alphabétique du schéma, qui fait écrire les détails avant la décision.
- En sortie native avec Ollama, le modèle ne voit pas le schéma.
- Sortie native réclamée à un fournisseur qui ne l'a pas : ignorée sans prévenir.
- Vérifier la sortie native en journalisant la requête : en Spring AI 2.0, le module OpenAI passe par OkHttp, pas par `RestClient` ; et la preuve de l'application par un résultat impossible sans elle.
- L'exemple qui contamine la réponse : prouvé en changeant une seule valeur.
- La température par défaut décidée par le serveur (1 pour gemma3 chez Ollama), et la température 0 qui rend stable sans rendre juste.
- Réponse coupée par `maxTokens` : l'exception parle d'un caractère inattendu, seul `finish_reason` dit la vérité.
- Un advisor ne voit pas le prompt exact : la consigne de format est ajoutée après lui, par le dernier maillon de la chaîne. Les jetons, eux, sont exacts.
- La mémoire de conversation montrée par la requête HTTP : le modèle relit tout le fil à chaque tour, et on le repaie à chaque tour ; un advisor de journalisation qui voit ou non l'historique selon son ordre.
- Tester la constance d'un agent à température 0 : varier la formulation, pas le tirage ; et stable ne veut pas dire juste (biais systématique aux cas frontières).
- La sortie native corrige le format, jamais une décision : le serveur ne connaît que le schéma.
- Faire raisonner le modèle avant la décision n'aide que si ce raisonnement vérifie les critères : sinon, il planifie le travail et la décision suit (un refus devenu requête).
