# Fenzo (Educative) : ce qu'il faut en retenir

*Veille du 29 novembre 2026.*

## Ce que c'est
- Un agent d'apprentissage en SaaS lancé par l'équipe d'Educative, mais vendu comme un produit séparé. Il couvre tous les sujets.
- À partir d'une question, d'un sujet ou de documents importés, il génère en une minute environ un cours interactif : leçons courtes, exemples, exercices corrigés tout de suite, et un tuteur qui sait où on en est dans le cours.
- Gratuit pour commencer, avec une offre entreprise (sièges partagés, cours à assigner, suivi de complétion). Les cibles affichées sont les professionnels non techniques qui se forment à l'IA et les étudiants qui préparent un examen.
- En pratique, c'est un LLM auquel on impose un format pédagogique. On ne trouve aucun avis indépendant sérieux : les critiques élogieuses ressemblent à du contenu promotionnel.

## Verdict
- **Clientèle** : probable, grâce à la base d'Educative (plus de 3 millions de développeurs inscrits). Peu de quoi se protéger de la concurrence : ChatGPT, Gemini, NotebookLM et Claude offrent déjà des modes d'apprentissage inclus dans leurs abonnements. L'argent est probablement dans l'offre entreprise, pas chez les particuliers.
- **Valeur pour moi** : faible. Mon mode tuteur avec Claude (fiches, cartes Anki, journal des questions) est plus exigeant. Un cours généré se heurte au même plafond que les leçons générées que j'ai rejetées : pas de sources vérifiées, pas de jugement d'auteur.

## Ce que ça dit de mon marché
- Educative fabrique lui-même un générateur de cours écrits à la demande : le cours écrit générique est en train de se dévaluer.
- Ça conforte le recadrage : ne pas me battre sur la génération de contenu. Vendre ce qu'un générateur ne sait pas faire : un sous-système complet avec dépôt et tests, des pièges vécus, une progression vérifiée par quelqu'un qui l'a pratiquée.

## Idée à garder pour plus tard
- **Un tuteur contextuel attaché à un atelier payant** : il répond à partir de mon contenu et du code de l'atelier, à l'étape où l'apprenant bloque.
- C'est aussi un projet de backend IA (RAG sur mon contenu, Spring AI, coût par utilisateur), donc un fil rouge possible qui sert à la fois les compétences et la vitrine.
- Il renforce l'atelier au lieu de le remplacer.
- Conditions : seulement après le premier atelier payant, hors du cadrage actuel. Vérifier d'abord que le coût des appels au LLM reste compatible avec l'objectif de couvrir l'hébergement.
