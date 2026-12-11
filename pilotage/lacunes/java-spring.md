# Lacunes : Java et Spring

Ce que les séances montrent que je ne maîtrise pas encore, et ce qui est prévu pour y remédier. Claude complète ce fichier à chaque séance.

| Lacune observée | Où | Ce qui est prévu |
|---|---|---|
| Génériques à l'exécution : effacement de type (`List<Ma>` ne devient que `List`), sous-classe anonyme qui garde le type générique (`ParameterizedTypeReference`, les `{}`), lecture par réflexion (`getGenericSuperclass()`) | Spring AI, Output Converters, 1er déc. | Note N16 de « appeler un LLM », carte Anki ; constaté en kata le soir même (note N19) ; `ParameterizedTypeReference` encore employé pour un type non générique le 2 déc. ; tutoriel Java d'Oracle, pages « Type Erasure » et « Restrictions on Generics », créneau à fixer |
| `Resource` confondue avec son contenu : `String.valueOf(resource)` donne sa description, pas le texte du fichier ; `classpath:` part de `src/main/resources/` (sous-dossier oublié) | Agent analyste, 5 déc. | Carte Anki ; vérification par `journal-http` |
