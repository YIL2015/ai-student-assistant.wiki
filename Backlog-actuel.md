# Backlog actuel (avant réorganisation)

> Copie du backlog de l'équipe tel qu'il est dans *EPIC 1.docx* et le GitHub Project au 29/10/2026, avec des remarques 💬. La proposition est dans [[Backlog]] ; le pourquoi dans [[Analyse du backlog|Analyse-du-backlog]].

Légende : ✅ Done · 🔍 In review · 📌 Sprint Backlog · 🗂️ Backlog · ⚠️ pas encore d'issue · 💬 remarque

## Vue d'ensemble

| Epic | Nom | US | ✅ Done | 🔍 Review | 📌 Sprint | 🗂️ Backlog | ⚠️ Sans issue |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | [Plateforme IA / Open WebUI](#epic-1--plateforme-ia--open-webui) | 7 | 4 | 0 | 3 | 0 | 0 |
| 2 | [Gestion des cours et connaissances](#epic-2--gestion-des-cours-et-connaissances) | 7 | 3 | 0 | 4 | 0 | 0 |
| 3 | [Assistant conversationnel](#epic-3--assistant-conversationnel) | 6 | 2 | 2 | 2 | 0 | 0 |
| 4 | [Examens](#epic-4--examens) | 8 | 0 | 0 | 0 | 8 | 0 |
| 5 | [Exercices](#epic-5--exercices) | 8 | 0 | 0 | 0 | 8 | 0 |
| 6 | [Identification des lacunes](#epic-6--identification-des-lacunes) | 7 | 0 | 0 | 0 | 7 | 0 |
| 7 | [Planificateur de révision](#epic-7--planificateur-de-révision) | 7 | 0 | 0 | 0 | 7 | 0 |
| 8 | [Suivi de progression](#epic-8--suivi-de-progression) | 6 | 0 | 0 | 0 | 6 | 0 |
| 9 | [Entraînement oral](#epic-9--entraînement-oral) | 8 | 0 | 0 | 0 | 8 | 0 |
| 10 | [Station Raspberry Pi](#epic-10--station-raspberry-pi) | 8 | 0 | 0 | 0 | 8 | 0 |
| 11 | [Utilisateurs et personnalisation](#epic-11--utilisateurs-et-personnalisation) | 5 | 0 | 0 | 0 | 5 | 0 |
| 12 | [Interface utilisateur](#epic-12--interface-utilisateur) | 5 | 0 | 0 | 5 | 0 | 0 |
| 13 | [Backend / API / intégration](#epic-13--backend--api--intégration) | 6 | 0 | 0 | 6 | 0 | 0 |
| 14 | [Tests et évaluation IA](#epic-14--tests-et-évaluation-ia) | 5 | 0 | 0 | 0 | 5 | 0 |
| 15 | [Déploiement et documentation](#epic-15--déploiement-et-documentation) | 8 | 1 | 0 | 0 | 6 | 1 |
| 16 | [Gestion des rappels de rendez-vous et de révision](#epic-16--gestion-des-rappels-de-rendez-vous-et-de-révision) | 17 | 0 | 0 | 0 | 10 | 7 |
| | **Total** | **118** | **10** | **2** | **20** | **78** | **8** |

*Données relevées le 29/10/2026.*


## Epic 1 – Plateforme IA / Open WebUI

- **US-01 · Intégrer Open WebUI** — ✅ Done · Sprint 2 · prio 8 · @YIL2015 · [issue #86](https://github.com/4B-cycle/T3042-projet-integration/issues/86)
  <br>*En tant que développeur, je veux intégrer Open WebUI au projet afin de disposer d'une interface d'interaction avec le modèle IA.*
- **US-02 · Connecter DeepSeek** — ✅ Done · Sprint 2 · prio 8 · @YIL2015 · [issue #82](https://github.com/4B-cycle/T3042-projet-integration/issues/82)
  <br>*En tant que développeur, je veux connecter DeepSeek à Open WebUI afin que l'application puisse utiliser le modèle IA.*
  <br>💬 Le titre parle de DeepSeek, mais le modèle réellement utilisé est **Mistral Small 2503 (Azure)** → renommer « Connecter le LLM ».
- **US-03 · Configurer le modèle IA** — ✅ Done · Sprint 2 · prio 8 · @YIL2015 · [issue #88](https://github.com/4B-cycle/T3042-projet-integration/issues/88)
  <br>*En tant qu'administrateur, je veux pouvoir configurer les paramètres du modèle afin d'adapter son comportement aux besoins pédagogiques.*
- **US-04 · Configurer le comportement pédagogique** — ✅ Done · Sprint 2 · prio 8 · @NSJ25 · [issue #89](https://github.com/4B-cycle/T3042-projet-integration/issues/89)
  <br>*En tant qu'administrateur, je veux définir les instructions de l'agent afin qu'il adopte un comportement adapté à l'apprentissage.*
- **US-05 · Gérer les erreurs du modèle** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @Audreyyyyyyyyyy · [issue #90](https://github.com/4B-cycle/T3042-projet-integration/issues/90)
  <br>*En tant qu'étudiant, je veux recevoir un message compréhensible lorsque le modèle IA rencontre une erreur afin de comprendre que ma demande n'a pas pu être traitée.*
- **US-06 · Changer de modèle IA** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @Audreyyyyyyyyyy · [issue #91](https://github.com/4B-cycle/T3042-projet-integration/issues/91)
  <br>*En tant qu'administrateur, je veux pouvoir changer de modèle IA afin de pouvoir tester différents modèles.*
- **US-07 · Limiter les réponses hors sujet** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @Audreyyyyyyyyyy · [issue #92](https://github.com/4B-cycle/T3042-projet-integration/issues/92)
  <br>*En tant qu'étudiant, je veux que l'agent reste centré sur mes matières afin d'éviter les réponses inutiles ou hors contexte.*

## Epic 2 – Gestion des cours et connaissances

- **US-08 · Importer un support** — ✅ Done · Sprint 2 · prio 8 · @oumou004 · [issue #93](https://github.com/4B-cycle/T3042-projet-integration/issues/93)
  <br>*En tant qu'administrateur, je veux importer un support de cours afin de rendre son contenu accessible à l'agent.*
- **US-09 · Gérer plusieurs formats** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #94](https://github.com/4B-cycle/T3042-projet-integration/issues/94)
  <br>*En tant qu'administrateur, je veux importer différents formats de documents afin de pouvoir utiliser les supports existants.*
  <br>📝 Exemples : PDF, DOCX, TXT...
- **US-10 · Associer un support à une matière** — ✅ Done · Sprint 2 · prio 8 · @NSJ25, @oumou004 · [issue #96](https://github.com/4B-cycle/T3042-projet-integration/issues/96)
  <br>*En tant qu'administrateur, je veux associer un support à une matière afin que l'agent puisse identifier son contexte.*
- **US-11 · Mettre à jour un support** — ✅ Done · Sprint 2 · prio 8 · @NSJ25 · [issue #97](https://github.com/4B-cycle/T3042-projet-integration/issues/97)
  <br>*En tant qu'administrateur, je veux remplacer un support afin que l'agent utilise les informations les plus récentes.*
- **US-12 · Supprimer un support** — 📌 Sprint Backlog · Sprint 2 · prio 3 · [issue #98](https://github.com/4B-cycle/T3042-projet-integration/issues/98)
  <br>*En tant qu'administrateur, je veux supprimer un support afin que son contenu ne soit plus utilisé.*
- **US-13 · Rechercher dans les supports** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @4B-cycle · [issue #99](https://github.com/4B-cycle/T3042-projet-integration/issues/99)
  <br>*En tant qu'agent IA, je veux rechercher les informations pertinentes dans les supports afin de pouvoir répondre aux questions des étudiants.*
  <br>💬 Assignée au compte d'équipe `4B-cycle` → assigner une vraie personne.
- **US-14 · Citer les sources** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @4B-cycle · [issue #100](https://github.com/4B-cycle/T3042-projet-integration/issues/100)
  <br>*En tant qu'étudiant, je veux connaître le support utilisé pour répondre à ma question afin de pouvoir vérifier l'information.*
  <br>💬 Assignée au compte d'équipe `4B-cycle` → assigner une vraie personne.

## Epic 3 – Assistant conversationnel

- **US-15 · Poser une question** — 🔍 In review · Sprint 2 · prio 8 · @he201956 · [issue #101](https://github.com/4B-cycle/T3042-projet-integration/issues/101)
  <br>*En tant qu'étudiant, je veux poser une question à l'agent afin d'obtenir de l'aide dans mon apprentissage.*
- **US-16 · Obtenir une explication** — 🔍 In review · Sprint 2 · prio 8 · @he201956 · [issue #102](https://github.com/4B-cycle/T3042-projet-integration/issues/102)
  <br>*En tant qu'étudiant, je veux demander une explication d'une notion afin de mieux comprendre la matière.*
- **US-17 · Demander une reformulation** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #103](https://github.com/4B-cycle/T3042-projet-integration/issues/103)
  <br>*En tant qu'étudiant, je veux demander à l'agent de reformuler une explication afin de l'obtenir sous une forme plus compréhensible.*
- **US-18 · Demander une explication simplifiée** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #104](https://github.com/4B-cycle/T3042-projet-integration/issues/104)
  <br>*En tant qu'étudiant, je veux demander une explication adaptée à mon niveau afin de comprendre une notion difficile.*
- **US-19 · Demander un exemple** — ✅ Done · Sprint 2 · prio 8 · @oumou004 · [issue #105](https://github.com/4B-cycle/T3042-projet-integration/issues/105)
  <br>*En tant qu'étudiant, je veux demander un exemple concret afin de mieux comprendre une notion théorique.*
- **US-20 · Conserver le contexte** — ✅ Done · Sprint 2 · prio 8 · @NSJ25 · [issue #106](https://github.com/4B-cycle/T3042-projet-integration/issues/106)
  <br>*En tant qu'étudiant, je veux que l'agent conserve le contexte de ma conversation afin de pouvoir poser des questions complémentaires.*

## Epic 4 – Examens

- **US-21 · Générer un examen** — 🗂️ Backlog · [issue #107](https://github.com/4B-cycle/T3042-projet-integration/issues/107)
  <br>*En tant qu'étudiant, je veux générer un examen afin de m'entraîner dans les conditions d'une évaluation.*
- **US-22 · Choisir la matière** — 🗂️ Backlog · [issue #117](https://github.com/4B-cycle/T3042-projet-integration/issues/117)
  <br>*En tant qu'étudiant, je veux choisir la matière de mon examen afin de m'entraîner sur un cours précis.*
- **US-23 · Choisir les chapitres** — 🗂️ Backlog · [issue #109](https://github.com/4B-cycle/T3042-projet-integration/issues/109)
  <br>*En tant qu'étudiant, je veux sélectionner les chapitres à utiliser afin de cibler mes révisions.*
- **US-24 · Choisir la difficulté** — 🗂️ Backlog · [issue #110](https://github.com/4B-cycle/T3042-projet-integration/issues/110)
  <br>*En tant qu'étudiant, je veux choisir le niveau de difficulté afin d'adapter l'examen à mon niveau.*
- **US-25 · Choisir le nombre de questions** — 🗂️ Backlog · [issue #111](https://github.com/4B-cycle/T3042-projet-integration/issues/111)
  <br>*En tant qu'étudiant, je veux choisir le nombre de questions afin d'adapter la durée de mon entraînement.*
- **US-26 · Choisir le type de questions** — 🗂️ Backlog · [issue #118](https://github.com/4B-cycle/T3042-projet-integration/issues/118)
  <br>*En tant qu'étudiant, je veux choisir le type de questions afin de varier mes entraînements.*
  <br>📝 Exemples : QCM, vrai/faux, questions ouvertes, exercices...
- **US-27 · Corriger un examen** — 🗂️ Backlog · [issue #119](https://github.com/4B-cycle/T3042-projet-integration/issues/119)
  <br>*En tant qu'étudiant, je veux obtenir une correction de mon examen afin de connaître mes erreurs.*
- **US-28 · Obtenir une explication des erreurs** — 🗂️ Backlog · [issue #122](https://github.com/4B-cycle/T3042-projet-integration/issues/122)
  <br>*En tant qu'étudiant, je veux obtenir une explication pour chaque erreur afin de comprendre mes difficultés.*

## Epic 5 – Exercices

- **US-29 · Générer un exercice** — 🗂️ Backlog · [issue #123](https://github.com/4B-cycle/T3042-projet-integration/issues/123)
  <br>*En tant qu'étudiant, je veux générer un exercice sur une notion afin de m'entraîner.*
- **US-30 · Choisir la difficulté** — 🗂️ Backlog · [issue #125](https://github.com/4B-cycle/T3042-projet-integration/issues/125)
  <br>*En tant qu'étudiant, je veux choisir la difficulté d'un exercice afin d'adapter mon entraînement.*
- **US-31 · Choisir un thème** — 🗂️ Backlog · [issue #126](https://github.com/4B-cycle/T3042-projet-integration/issues/126)
  <br>*En tant qu'étudiant, je veux choisir un thème afin de travailler une notion spécifique.*
- **US-32 · Répondre à un exercice** — 🗂️ Backlog · [issue #133](https://github.com/4B-cycle/T3042-projet-integration/issues/133)
  <br>*En tant qu'étudiant, je veux répondre à un exercice afin de tester mes connaissances.*
- **US-33 · Vérifier ma réponse** — 🗂️ Backlog · [issue #128](https://github.com/4B-cycle/T3042-projet-integration/issues/128)
  <br>*En tant qu'étudiant, je veux vérifier ma réponse afin de savoir si mon raisonnement est correct.*
- **US-34 · Obtenir un indice** — 🗂️ Backlog · [issue #129](https://github.com/4B-cycle/T3042-projet-integration/issues/129)
  <br>*En tant qu'étudiant, je veux demander un indice lorsque je suis bloqué afin de pouvoir continuer l'exercice sans obtenir directement la réponse.*
- **US-35 · Obtenir la correction** — 🗂️ Backlog · [issue #130](https://github.com/4B-cycle/T3042-projet-integration/issues/130)
  <br>*En tant qu'étudiant, je veux consulter la correction afin de comprendre la solution attendue.*
- **US-36 · Reformuler la correction** — 🗂️ Backlog · [issue #131](https://github.com/4B-cycle/T3042-projet-integration/issues/131)
  <br>*En tant qu'étudiant, je veux demander à l'agent de reformuler une correction afin d'obtenir une explication adaptée à ma compréhension.*

## Epic 6 – Identification des lacunes

- **US-37 · Enregistrer les résultats** — 🗂️ Backlog · [issue #132](https://github.com/4B-cycle/T3042-projet-integration/issues/132)
  <br>*En tant que système, je veux enregistrer les résultats des exercices et examens afin d'analyser les performances de l'étudiant.*
- **US-38 · Analyser les erreurs** — 🗂️ Backlog · [issue #134](https://github.com/4B-cycle/T3042-projet-integration/issues/134)
  <br>*En tant que système, je veux analyser les erreurs commises afin d'identifier les notions mal maîtrisées.*
- **US-39 · Identifier les lacunes** — 🗂️ Backlog · [issue #135](https://github.com/4B-cycle/T3042-projet-integration/issues/135)
  <br>*En tant qu'étudiant, je veux connaître mes lacunes afin de savoir quelles notions je dois retravailler.*
- **US-40 · Mesurer le niveau par notion** — 🗂️ Backlog · [issue #136](https://github.com/4B-cycle/T3042-projet-integration/issues/136)
  <br>*En tant qu'étudiant, je veux voir mon niveau pour chaque notion afin d'identifier mes points forts et mes points faibles.*
- **US-41 · Détecter les lacunes récurrentes** — 🗂️ Backlog · [issue #137](https://github.com/4B-cycle/T3042-projet-integration/issues/137)
  <br>*En tant qu'étudiant, je veux que l'application détecte les erreurs répétées afin d'identifier les difficultés persistantes.*
- **US-42 · Recommander du contenu** — 🗂️ Backlog · [issue #138](https://github.com/4B-cycle/T3042-projet-integration/issues/138)
  <br>*En tant qu'étudiant, je veux recevoir des recommandations adaptées à mes lacunes afin de progresser.*
- **US-43 · Générer un exercice ciblé** — 🗂️ Backlog · [issue #139](https://github.com/4B-cycle/T3042-projet-integration/issues/139)
  <br>*En tant qu'étudiant, je veux pouvoir générer automatiquement un exercice sur une lacune identifiée afin de travailler spécifiquement cette notion.*

## Epic 7 – Planificateur de révision

- **US-44 · Définir une date d'examen** — 🗂️ Backlog · [issue #140](https://github.com/4B-cycle/T3042-projet-integration/issues/140)
  <br>*En tant qu'étudiant, je veux indiquer la date de mon examen afin que l'application puisse planifier mes révisions.*
- **US-45 · Indiquer mon temps disponible** — 🗂️ Backlog · [issue #141](https://github.com/4B-cycle/T3042-projet-integration/issues/141)
  <br>*En tant qu'étudiant, je veux indiquer le temps que je peux consacrer aux révisions afin d'obtenir un planning réaliste.*
- **US-46 · Sélectionner les matières** — 🗂️ Backlog · [issue #142](https://github.com/4B-cycle/T3042-projet-integration/issues/142)
  <br>*En tant qu'étudiant, je veux sélectionner les matières à réviser afin de construire mon planning.*
- **US-47 · Générer un planning** — 🗂️ Backlog · [issue #143](https://github.com/4B-cycle/T3042-projet-integration/issues/143)
  <br>*En tant qu'étudiant, je veux générer automatiquement un planning afin d'organiser mes révisions.*
- **US-48 · Adapter le planning aux lacunes** — 🗂️ Backlog · [issue #144](https://github.com/4B-cycle/T3042-projet-integration/issues/144)
  <br>*En tant qu'étudiant, je veux que mon planning tienne compte de mes lacunes afin de consacrer davantage de temps aux notions difficiles.*
- **US-49 · Marquer une séance comme terminée** — 🗂️ Backlog · [issue #145](https://github.com/4B-cycle/T3042-projet-integration/issues/145)
  <br>*En tant qu'étudiant, je veux indiquer qu'une séance est terminée afin de suivre mon avancement.*
- **US-50 · Réorganiser le planning** — 🗂️ Backlog · [issue #146](https://github.com/4B-cycle/T3042-projet-integration/issues/146)
  <br>*En tant qu'étudiant, je veux pouvoir modifier ou réorganiser mon planning afin de l'adapter aux imprévus.*

## Epic 8 – Suivi de progression

- **US-51 · Consulter ma progression** — 🗂️ Backlog · [issue #147](https://github.com/4B-cycle/T3042-projet-integration/issues/147)
  <br>*En tant qu'étudiant, je veux consulter ma progression afin de voir mon évolution.*
- **US-52 · Consulter mes scores** — 🗂️ Backlog · [issue #148](https://github.com/4B-cycle/T3042-projet-integration/issues/148)
  <br>*En tant qu'étudiant, je veux consulter mes scores aux exercices et examens afin d'évaluer mes performances.*
- **US-53 · Visualiser mes points forts** — 🗂️ Backlog · [issue #149](https://github.com/4B-cycle/T3042-projet-integration/issues/149)
  <br>*En tant qu'étudiant, je veux identifier mes points forts afin de connaître les notions que je maîtrise.*
- **US-54 · Visualiser mes points faibles** — 🗂️ Backlog · [issue #150](https://github.com/4B-cycle/T3042-projet-integration/issues/150)
  <br>*En tant qu'étudiant, je veux identifier mes points faibles afin de savoir quelles notions retravailler.*
- **US-55 · Consulter mon historique** — 🗂️ Backlog · [issue #151](https://github.com/4B-cycle/T3042-projet-integration/issues/151)
  <br>*En tant qu'étudiant, je veux consulter mon historique d'entraînement afin de suivre mes activités précédentes.*
- **US-56 · Voir l'évolution de mon niveau** — 🗂️ Backlog · [issue #152](https://github.com/4B-cycle/T3042-projet-integration/issues/152)
  <br>*En tant qu'étudiant, je veux visualiser l'évolution de mon niveau afin de mesurer mes progrès.*

## Epic 9 – Entraînement oral

- **US-57 · Démarrer une session orale** — 🗂️ Backlog · [issue #153](https://github.com/4B-cycle/T3042-projet-integration/issues/153)
  <br>*En tant qu'étudiant, je veux démarrer une session d'entraînement oral afin de m'entraîner à répondre verbalement.*
- **US-58 · Générer une question orale** — 🗂️ Backlog · [issue #154](https://github.com/4B-cycle/T3042-projet-integration/issues/154)
  <br>*En tant qu'étudiant, je veux recevoir une question oralement afin de m'entraîner à expliquer une notion.*
- **US-59 · Répondre oralement** — 🗂️ Backlog · [issue #155](https://github.com/4B-cycle/T3042-projet-integration/issues/155)
  <br>*En tant qu'étudiant, je veux répondre oralement à une question afin de simuler une interrogation orale.*
- **US-60 · Transcrire ma réponse** — 🗂️ Backlog · [issue #156](https://github.com/4B-cycle/T3042-projet-integration/issues/156)
  <br>*En tant que système, je veux transformer ma réponse vocale en texte afin de pouvoir l'analyser.*
- **US-61 · Analyser ma réponse** — 🗂️ Backlog · [issue #157](https://github.com/4B-cycle/T3042-projet-integration/issues/157)
  <br>*En tant qu'étudiant, je veux que l'IA analyse ma réponse afin d'évaluer sa pertinence.*
- **US-62 · Recevoir un feedback oral** — 🗂️ Backlog · [issue #158](https://github.com/4B-cycle/T3042-projet-integration/issues/158)
  <br>*En tant qu'étudiant, je veux recevoir un feedback sur ma réponse afin de comprendre mes erreurs.*
- **US-63 · Adapter les questions** — 🗂️ Backlog · [issue #159](https://github.com/4B-cycle/T3042-projet-integration/issues/159)
  <br>*En tant qu'étudiant, je veux que les questions suivantes s'adaptent à mes réponses afin d'avoir un entraînement personnalisé.*
- **US-64 · Terminer une session orale** — 🗂️ Backlog · [issue #160](https://github.com/4B-cycle/T3042-projet-integration/issues/160)
  <br>*En tant qu'étudiant, je veux terminer une session et recevoir un bilan afin de connaître ma performance.*

## Epic 10 – Station Raspberry Pi

- **US-65 · Configurer le Raspberry Pi** — 🗂️ Backlog · [issue #161](https://github.com/4B-cycle/T3042-projet-integration/issues/161)
  <br>*En tant que développeur, je veux configurer le Raspberry Pi afin qu'il puisse exécuter l'application de la station.*
- **US-66 · Connecter le microphone** — 🗂️ Backlog · [issue #162](https://github.com/4B-cycle/T3042-projet-integration/issues/162)
  <br>*En tant qu'étudiant, je veux pouvoir parler à la station via un microphone afin de répondre aux questions.*
- **US-67 · Connecter le haut-parleur** — 🗂️ Backlog · [issue #163](https://github.com/4B-cycle/T3042-projet-integration/issues/163)
  <br>*En tant qu'étudiant, je veux entendre les questions et les feedbacks grâce au haut-parleur.*
- **US-68 · Connecter l'écran LCD** — 🗂️ Backlog · [issue #164](https://github.com/4B-cycle/T3042-projet-integration/issues/164)
  <br>*En tant qu'étudiant, je veux voir les informations importantes sur l'écran LCD afin d'interagir avec la station.*
- **US-69 · Afficher une question sur l'écran** — 🗂️ Backlog · [issue #165](https://github.com/4B-cycle/T3042-projet-integration/issues/165)
  <br>*En tant qu'étudiant, je veux voir la question sur l'écran afin de pouvoir la consulter pendant mon entraînement.*
- **US-70 · Afficher le résultat** — 🗂️ Backlog · [issue #166](https://github.com/4B-cycle/T3042-projet-integration/issues/166)
  <br>*En tant qu'étudiant, je veux voir mon résultat sur l'écran afin de connaître ma performance.*
- **US-71 · Communiquer avec le backend** — 🗂️ Backlog · [issue #167](https://github.com/4B-cycle/T3042-projet-integration/issues/167)
  <br>*En tant que station, je veux communiquer avec le backend afin d'envoyer les réponses et récupérer les questions.*
- **US-72 · Démarrer automatiquement la station** — 🗂️ Backlog · [issue #168](https://github.com/4B-cycle/T3042-projet-integration/issues/168)
  <br>*En tant qu'étudiant, je veux que la station soit prête automatiquement au démarrage afin de pouvoir l'utiliser sans configuration manuelle.*

## Epic 11 – Utilisateurs et personnalisation

- **US-73 · Créer un compte** — 🗂️ Backlog · [issue #169](https://github.com/4B-cycle/T3042-projet-integration/issues/169)
  <br>*En tant qu'étudiant, je veux créer un compte afin de sauvegarder mes données.*
- **US-74 · Se connecter** — 🗂️ Backlog · [issue #170](https://github.com/4B-cycle/T3042-projet-integration/issues/170)
  <br>*En tant qu'étudiant, je veux me connecter afin d'accéder à mon espace personnel.*
- **US-75 · Gérer mon profil** — 🗂️ Backlog · [issue #171](https://github.com/4B-cycle/T3042-projet-integration/issues/171)
  <br>*En tant qu'étudiant, je veux gérer mon profil afin de personnaliser mon expérience.*
- **US-76 · Définir mes objectifs** — 🗂️ Backlog · [issue #172](https://github.com/4B-cycle/T3042-projet-integration/issues/172)
  <br>*En tant qu'étudiant, je veux définir mes objectifs d'apprentissage afin que l'agent puisse adapter ses recommandations.*
- **US-77 · Définir mon niveau** — 🗂️ Backlog · [issue #173](https://github.com/4B-cycle/T3042-projet-integration/issues/173)
  <br>*En tant qu'étudiant, je veux indiquer mon niveau afin que les exercices et explications soient adaptés à mes connaissances.*

## Epic 12 – Interface utilisateur

- **US-78 · Consulter le tableau de bord** — 📌 Sprint Backlog · Sprint 2 · prio 3 · [issue #174](https://github.com/4B-cycle/T3042-projet-integration/issues/174)
  <br>*En tant qu'étudiant, je veux accéder à un tableau de bord afin d'avoir une vue globale de mon apprentissage.*
- **US-79 · Accéder au chat** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #175](https://github.com/4B-cycle/T3042-projet-integration/issues/175)
  <br>*En tant qu'étudiant, je veux accéder facilement au chat afin d'interagir avec l'agent.*
- **US-80 · Accéder aux exercices et examens** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #176](https://github.com/4B-cycle/T3042-projet-integration/issues/176)
  <br>*En tant qu'étudiant, je veux accéder facilement aux exercices et examens afin de pouvoir m'entraîner.*
- **US-81 · Accéder au planning** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #177](https://github.com/4B-cycle/T3042-projet-integration/issues/177)
  <br>*En tant qu'étudiant, je veux consulter mon planning depuis l'interface afin d'organiser mes révisions.*
- **US-82 · Consulter mes lacunes et ma progression** — 📌 Sprint Backlog · Sprint 2 · prio 2 · [issue #178](https://github.com/4B-cycle/T3042-projet-integration/issues/178)
  <br>*En tant qu'étudiant, je veux consulter mes lacunes et ma progression afin de suivre mon apprentissage.*

## Epic 13 – Backend / API / intégration

- **US-83 · Créer l'API de communication avec l'IA** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #179](https://github.com/4B-cycle/T3042-projet-integration/issues/179)
  <br>*En tant que développeur, je veux créer une API permettant au système de communiquer avec le modèle IA afin d'intégrer ses réponses dans l'application.*
- **US-84 · Créer l'API des exercices et examens** — 📌 Sprint Backlog · Sprint 2 · prio 3 · [issue #180](https://github.com/4B-cycle/T3042-projet-integration/issues/180)
  <br>*En tant que développeur, je veux exposer des endpoints pour les exercices et examens afin que le frontend puisse utiliser ces fonctionnalités.*
- **US-85 · Créer l'API du planning** — 📌 Sprint Backlog · Sprint 2 · prio 3 · [issue #181](https://github.com/4B-cycle/T3042-projet-integration/issues/181)
  <br>*En tant que développeur, je veux créer une API de gestion du planning afin de permettre au frontend de gérer les révisions.*
- **US-86 · Créer l'API des performances** — 📌 Sprint Backlog · Sprint 2 · prio 3 · [issue #182](https://github.com/4B-cycle/T3042-projet-integration/issues/182)
  <br>*En tant que développeur, je veux créer une API permettant de récupérer les performances afin d'afficher les progrès et lacunes.*
- **US-87 · Créer l'API de la station** — 📌 Sprint Backlog · Sprint 2 · prio 5 · [issue #183](https://github.com/4B-cycle/T3042-projet-integration/issues/183)
  <br>*En tant que développeur, je veux créer une API permettant au Raspberry Pi de communiquer avec le système afin de gérer les sessions orales.*
- **US-88 · Gérer les erreurs API** — 📌 Sprint Backlog · Sprint 2 · prio 8 · @he201956 · [issue #184](https://github.com/4B-cycle/T3042-projet-integration/issues/184)
  <br>*En tant que développeur, je veux centraliser la gestion des erreurs afin de rendre l'application plus robuste.*

## Epic 14 – Tests et évaluation IA

- **US-89 · Tester les réponses de l'agent** — 🗂️ Backlog · [issue #185](https://github.com/4B-cycle/T3042-projet-integration/issues/185)
  <br>*En tant que développeur, je veux tester les réponses de l'agent afin de vérifier leur pertinence.*
- **US-90 · Tester les examens générés** — 🗂️ Backlog · [issue #186](https://github.com/4B-cycle/T3042-projet-integration/issues/186)
  <br>*En tant que développeur, je veux tester les examens générés afin de vérifier leur cohérence avec les cours.*
- **US-91 · Tester les corrections** — 🗂️ Backlog · [issue #187](https://github.com/4B-cycle/T3042-projet-integration/issues/187)
  <br>*En tant que développeur, je veux tester les corrections afin de vérifier que les réponses des étudiants sont correctement évaluées.*
- **US-92 · Tester l'identification des lacunes** — 🗂️ Backlog · [issue #188](https://github.com/4B-cycle/T3042-projet-integration/issues/188)
  <br>*En tant que développeur, je veux tester l'identification des lacunes afin de vérifier la pertinence des recommandations.*
- **US-93 · Tester l'entraînement oral** — 🗂️ Backlog · [issue #189](https://github.com/4B-cycle/T3042-projet-integration/issues/189)
  <br>*En tant que développeur, je veux tester la transcription et l'analyse des réponses vocales afin de vérifier le fonctionnement de la station.*

## Epic 15 – Déploiement et documentation

- **US-94 · Conteneuriser l'application** — 🗂️ Backlog · [issue #190](https://github.com/4B-cycle/T3042-projet-integration/issues/190)
  <br>*En tant que développeur, je veux conteneuriser les composants de l'application afin de faciliter son déploiement.*
- **US-95 · Configurer l'environnement** — 🗂️ Backlog · [issue #191](https://github.com/4B-cycle/T3042-projet-integration/issues/191)
  <br>*En tant que développeur, je veux configurer les variables d'environnement afin de séparer les paramètres de développement et de production.*
- **US-96 · Déployer l'application** — 🗂️ Backlog · [issue #192](https://github.com/4B-cycle/T3042-projet-integration/issues/192)
  <br>*En tant que développeur, je veux déployer l'application afin qu'elle soit accessible aux étudiants.*
- **US-97 · Configurer le Raspberry Pi** — ✅ Done · @NSJ25 · [issue #193](https://github.com/4B-cycle/T3042-projet-integration/issues/193)
  <br>*En tant que développeur, je veux préparer une image/configuration reproductible du Raspberry Pi afin de pouvoir réinstaller facilement la station.*
  <br>💬 Done **sans sprint** → la rattacher au Sprint 2.
- **US-98 · Documenter l'architecture** — 🗂️ Backlog · [issue #194](https://github.com/4B-cycle/T3042-projet-integration/issues/194)
  <br>*En tant que développeur, je veux documenter l'architecture afin de permettre aux membres du groupe de comprendre le fonctionnement du système.*
- **US-99 · Documenter l'installation** — ⚠️ pas d'issue
  <br>*En tant que développeur, je veux documenter l'installation afin qu'un autre développeur puisse reproduire l'environnement.*
- **US-100 · Documenter l'utilisation** — 🗂️ Backlog · [issue #196](https://github.com/4B-cycle/T3042-projet-integration/issues/196)
  <br>*En tant qu'étudiant, je veux disposer d'une documentation d'utilisation afin de comprendre comment utiliser la plateforme.*
- **US-101 · Documenter les choix techniques** — 🗂️ Backlog · [issue #197](https://github.com/4B-cycle/T3042-projet-integration/issues/197)
  <br>*En tant que développeur, je veux documenter les choix techniques afin de justifier les technologies utilisées dans le projet.*

## Epic 16 – Gestion des rappels de rendez-vous et de révision

- **US-102 · Créer un rappel** — 🗂️ Backlog · [issue #198](https://github.com/4B-cycle/T3042-projet-integration/issues/198)
  <br>*En tant qu'étudiant, je veux créer un rappel avec un titre, une date et une heure afin de me souvenir d'un événement important.*
- **US-103 · Consulter mes rappels** — 🗂️ Backlog · [issue #199](https://github.com/4B-cycle/T3042-projet-integration/issues/199)
  <br>*En tant qu'étudiant, je veux consulter la liste de mes rappels afin de connaître les événements à venir.*
- **US-104 · Modifier un rappel** — 🗂️ Backlog · [issue #200](https://github.com/4B-cycle/T3042-projet-integration/issues/200)
  <br>*En tant qu'étudiant, je veux modifier un rappel existant afin de tenir compte des changements de date ou d'heure.*
- **US-105 · Supprimer un rappel** — 🗂️ Backlog · [issue #201](https://github.com/4B-cycle/T3042-projet-integration/issues/201)
  <br>*En tant qu'étudiant, je veux supprimer un rappel afin de ne plus recevoir de notifications concernant un événement annulé.*
- **US-106 · Recevoir un rappel avant un rendez-vous** — 🗂️ Backlog · [issue #202](https://github.com/4B-cycle/T3042-projet-integration/issues/202)
  <br>*En tant qu'étudiant, je veux recevoir une notification avant un rendez-vous afin de ne pas l'oublier.*
  <br>💬 Prototype déjà fait dans le serveur MCP (rappels Moodle + notification ntfy à 72 h / 24 h / 2 h).
- **US-107 · Personnaliser le délai du rappel** — 🗂️ Backlog · [issue #203](https://github.com/4B-cycle/T3042-projet-integration/issues/203)
  <br>*En tant qu'étudiant, je veux choisir le délai de notification avant un événement afin de recevoir le rappel au moment qui me convient.*
  <br>📝 Exemples : 10 minutes, 30 minutes, 1 heure ou 1 jour avant.
- **US-108 · Recevoir des rappels de révision** — 🗂️ Backlog · [issue #204](https://github.com/4B-cycle/T3042-projet-integration/issues/204)
  <br>*En tant qu'étudiant, je veux recevoir des rappels avant mes séances de révision planifiées afin de respecter mon planning d'étude.*
- **US-109 · Recevoir un rappel avant un examen** — 🗂️ Backlog · [issue #205](https://github.com/4B-cycle/T3042-projet-integration/issues/205)
  <br>*En tant qu'étudiant, je veux recevoir des rappels avant la date d'un examen afin de me préparer suffisamment tôt.*
- **US-110 · Marquer un rappel comme terminé** — 🗂️ Backlog · [issue #206](https://github.com/4B-cycle/T3042-projet-integration/issues/206)
  <br>*En tant qu'étudiant, je veux marquer un rappel comme terminé afin de distinguer les événements réalisés de ceux qui restent à venir.*
- **US-111 · Reporter un rappel** — 🗂️ Backlog · [issue #207](https://github.com/4B-cycle/T3042-projet-integration/issues/207)
  <br>*En tant qu'étudiant, je veux reporter un rappel à une autre date ou heure afin de l'adapter à mes disponibilités.*
- **US-112 · Choisir le canal de notification** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux choisir mon canal de notification afin de recevoir mes rappels de la manière qui me convient.*
  <br>📝 Exemples : notification dans l'application, notification sur la station ou e-mail, selon les canaux implémentés.
- **US-113 · Configurer les préférences de notification** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux activer ou désactiver certains types de rappels afin de contrôler les notifications que je reçois.*
- **US-114 · Éviter les rappels en double** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux ne recevoir qu'une seule notification par rappel programmé afin d'éviter les notifications répétitives involontaires.*
  <br>💬 Prototype déjà fait : chaque palier n'est envoyé qu'une fois (`palier_notifie`).
- **US-115 · Gérer les rappels manqués** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux être informé des rappels manqués lorsque je reviens sur l'application afin de retrouver les événements que j'ai oubliés.*
- **US-116 · Consulter les rappels sur la station Raspberry Pi** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux consulter mes prochains rappels sur la station afin de connaître mes échéances sans devoir ouvrir l'application Web.*
- **US-117 · Recevoir un rappel vocal** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux que la station Raspberry Pi m'annonce vocalement mes prochains rappels afin d'être averti même lorsque je ne consulte pas l'écran.*
- **US-118 · Synchroniser les rappels avec le planning** — ⚠️ pas d'issue
  <br>*En tant qu'étudiant, je veux que mes rappels soient synchronisés avec mon planificateur de révision afin que les séances planifiées puissent générer des rappels automatiquement.*
