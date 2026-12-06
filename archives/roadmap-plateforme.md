> **Archivé le 22 novembre 2026.** Remplacé le 19 novembre, pour l'usage du temps, par `claude/plans/roadmap-competences.md`. Conservé pour l'historique.

# Feuille de route de la plateforme — novembre 2026 → septembre 2027 (proposition du 17 novembre, révisée le même soir, à valider)

Cadre : décision du 17 novembre (`claude/pilotage/cadrage-2026-11.md`), priorités de contenu (`claude/archives/priorites-contenu.md`). Version 1 en lecture seule, en anglais et en français, visée fin mars 2027 ; version 2 (pratique payante) seulement si la lettre atteint son seuil.

## Principe
- **La génération n'est pas le goulot** : avec Claude Max, un cours se génère en quelques heures, en arrière-plan. Le goulot, c'est toi : lire, pratiquer, réécrire à ta manière, valider en anglais et en français.
- **Le travail en arrière-plan se lance en amont, hors de tes heures actives** : génération de la base d'un cours ou d'un article, implémentation d'une tâche technique par Claude Code. Tu lances avant de partir ou avant de dormir ; tu lis et tu relis pendant tes créneaux.
- **On génère un sujet quand tu vas le commencer**, pas des mois avant : sinon le stock de contenus non validés grossit (185 aujourd'hui).
- **Chaîne d'un contenu** : générer en arrière-plan (sourcé, anglais et français) → lire le support → pratiquer seul → résumé de mémoire → réécrire avec le LLM à ta manière → valider l'anglais → relire le français → publier.
- **Calibrer fin décembre** : mesurer ton débit réel et ajuster la cadence.
- **t1 (Java de base) vient plus tard** (décision de Natan, 17 nov.) : ni étudié ni publié avant la version 1.

## Semaine type jusqu'à la version 1 (12 h actives)
| Créneau | Durée | Activité | Volet |
|---|---|---|---|
| Mardi 8h30–9h30 | 1 h | Lire le support de la leçon ou de l'article en cours (généré en amont) | Contenu |
| Samedi 8h30–12h45 | 4 h 15 | Étudier et pratiquer seul le sujet en cours (leçons, motif, exemples Spring AI) | Contenu |
| Dimanche 8h30–11h | 2 h 30 | Réécrire, valider l'anglais, relire le français, préparer la publication | Contenu |
| Lundi 21h–22h30 | 1 h 30 | Rédiger l'article en cours à partir de tes notes et de la base générée | Contenu |
| Mardi 21h–22h30 | 1 h 30 | Technique : relire ce que Claude Code a fait, puis écrire la tâche suivante | Technique |
| Vendredi 21h–22h30 | 1 h 30 | Technique : tester, fusionner, écrire la tâche suivante | Technique |
| **Total** | **12 h 15** | **Contenu ≈ 9 h, technique ≈ 3 h** | |

**Lancements en arrière-plan** (5 à 10 min, hors des heures actives) :
- Dimanche vers 11h : lancer la génération de la base du prochain contenu (prête pour mardi).
- Mardi et vendredi vers 22h30 : lancer la tâche technique suivante dans Claude Code (tourne la nuit, relue au créneau suivant).

Hors plateforme, et matière première des articles : algorithmique lundi et vendredi 8h30–9h30 (le motif de la quinzaine) ; IA mercredi 21h–22h30 et dimanche 11h15–12h45 (Spring AI). Profil : jeudi 21h–22h30 jusqu'au 30 novembre (LinkedIn).

**Pourquoi un volet technique** : publier la version 1 demande du travail sur le code (pages générées à l'avance, page d'article, anglais et français, lettre d'information, mentions légales). Claude Code l'implémente en arrière-plan ; ton temps actif sert à écrire la tâche et à relire le résultat, comme dans ta méthode de travail habituelle (spécifier, faire implémenter, relire, fusionner).

## Les trois volets de la version 1
**Contenu** : environ 8 contenus validés à fin mars — articles IA (sortie structurée avec Spring AI 2 ; code Java plausible mais faux écrit par une IA ; RAG), articles « motifs d'entretien en Java », premières leçons de `calling-llms`.

**Front (réutiliser l'existant)** :
- Pages existantes à reprendre : accueil, catalogue, cours (`/cours/:sujet`), leçon (`/cours/:sujet/:lecon`), parcours.
- À créer : page d'article (nouvelle forme), « à propos » (vitrine), mentions légales, inscription à la lettre, choix anglais / français et adresses anglaises.
- À masquer en version 1 : compte, connexion, inscription, exercices exécutés, ateliers, séances.
- Constat du 17 nov. : pas de bibliothèque d'internationalisation, adresses et textes en français dans les composants.

**Backend et chaîne de publication** :
- Objectif : aucun serveur à faire tourner en version 1 (à vérifier). Pages générées à la construction à partir du build d'`ocp-curriculum` (aujourd'hui, les leçons passent par l'API puis S3).
- Contenus en anglais et en français dans la chaîne de génération ; forme « article » ajoutée au référentiel des formes.
- Hébergement statique (scénario A d'E5, ≈ 0–10 € par mois) ; prestataire de lettre d'information à choisir (petite étude).
- Version 2 en attente : comptes, progression, bac à sable Isolate, exercices exécutés, ateliers, paiement, verrou des droits d'accès.

## Calendrier
| Période | Contenu | Technique | Repère |
|---|---|---|---|
| 17 → 30 nov. | Vendredi 20 au soir : lancer la base de `calling-llms` (anglais et français). Samedi 21 : leçons 1–2, avec le projet Spring Boot 4 + Spring AI 2 (t-10). Motif Q1 (deux pointeurs) | Mardi 24 : relire le code — peut-on générer les pages de leçon à la construction ? Valider la liste des pages de la version 1 | Approche statique décidée |
| Décembre | `calling-llms` suite ; article 1 « Sortie structurée d'un LLM en Java (Spring AI 2) » ; article 2 « Deux pointeurs en Java » | Prototype de génération statique (leçon, cours) ; adresses et textes anglais / français pour les pages de la version 1 | 2 contenus validés ; débit mesuré |
| Janvier | `calling-llms` suite ; article « Code Java plausible mais faux écrit par une IA » ; motif de la quinzaine | Page d'article ; accueil et cours en mode version 1 ; inscription à la lettre ; aperçu privé non indexé | 4–5 contenus validés |
| Février | Article RAG (jalon IA) ; motif de la quinzaine ; leçons d'`algorithm-analysis` utiles aux motifs | « À propos », mentions légales ; titres, sitemap, hreflang | Contrat de mission relu (t-19) |
| Mars | Atteindre ≈ 8 contenus validés ; fixer le seuil de la lettre | Mise en ligne publique fin mars ; mesure d'audience simple et respectueuse | **31 mars : version 1 en ligne** |
| Avril | Article sur l'évaluation des réponses d'un LLM (jalon IA) ; 1–2 motifs | Corrections seulement | Naissance fin avril |
| Mai → août (mode réduit) | 1 publication par mois ; début du cours HTTP et REST | Maintenance seulement | — |
| Septembre 2027 | Bilan : la lettre a-t-elle atteint son seuil ? | Version 2 seulement si oui | Saison 3 : contenus de conception de systèmes avec la préparation Google |

## À faire à la prochaine séance
- Valider cette feuille de route.
- Découper décembre en tâches dans le cockpit.
- Choisir le prestataire de la lettre d'information.
