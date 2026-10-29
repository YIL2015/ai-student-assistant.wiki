# Analyse du backlog

Pourquoi réorganiser les 118 US en 40 ? Six constats sur l'[[ancien backlog|Backlog-actuel]], puis la correspondance complète.

## Les constats

| # | Constat | Exemple | Correction dans la proposition |
|---|---|---|---|
| 1 | **Trop d'US pour le temps restant** : environ 10 US terminées au Sprint 2, 3 sprints restants | 118 US, presque toutes celles du Sprint 2 en priorité 8 | MVP de 25 US réparties sur les Sprints 3 à 5 ; le reste en « Plus tard » |
| 2 | **26 US techniques** (« en tant que développeur / système / station ») : ce sont des tâches techniques | Epics 13 (API), 14 (Tests), 15 (Déploiement) | Devenues des **TT** rattachées à une US utilisateur, ou des critères de la Definition of Done |
| 3 | **Doublons** | US-65 = US-97 ; US-24 ≈ US-30 ; US-17 ≈ US-36 ; US-44 ≈ US-109 ; US-108 ≈ US-118 ; epics 6 et 8 | Fusionnés (voir le tableau ci-dessous) |
| 4 | **Ce qu'Open WebUI fait déjà** compté comme du développement | Créer un compte, se connecter, accéder au chat, garder le contexte | Une US par besoin (chat → US-01, compte → US-37) ; la configuration devient une TT |
| 5 | **US manquantes** | Import Moodle (déjà prototypé), LEDs, détection de présence, sécurité, une identité par étudiant | 6 nouvelles US : US-12, 23, 33, 35, 38, 40 |
| 6 | **US non testables** | « Analyser les erreurs », « Générer un planning » | Chaque US MVP a des critères Given/When/Then, dont un cas d'erreur |

## Décisions à prendre en groupe

1. Gardez-vous **Open WebUI seul** comme interface ? Si oui, l'ancien epic 12 (tableau de bord, pages dédiées) disparaît (proposé). Sinon, il faut ajouter des US d'interface.
2. Le **MVP** proposé vous convient-il ? Est-il réaliste pour 5 personnes en 3 sprints ?
3. **Canal de notification** : ntfy ? (US-24)
4. **Un assistant par cours** ou un seul ? (US-40)

## Correspondance ancien → nouveau

| Ancienne US | Titre | Devient |
|---:|---|---|
| 1 | Intégrer Open WebUI | TT de US-01 |
| 2 | Connecter DeepSeek | TT de US-01 |
| 3 | Configurer le modèle IA | US-07 |
| 4 | Configurer le comportement pédagogique | US-02 |
| 5 | Gérer les erreurs du modèle | US-05 |
| 6 | Changer de modèle IA | US-07 |
| 7 | Limiter les réponses hors sujet | US-06 |
| 8 | Importer un support | US-08 |
| 9 | Gérer plusieurs formats | US-08 |
| 10 | Associer un support à une matière | US-08 |
| 11 | Mettre à jour un support | US-09 |
| 12 | Supprimer un support | US-09 |
| 13 | Rechercher dans les supports | US-10 |
| 14 | Citer les sources | US-11 |
| 15 | Poser une question | US-01 |
| 16 | Obtenir une explication | US-02 |
| 17 | Demander une reformulation | US-03 |
| 18 | Demander une explication simplifiée | US-03 |
| 19 | Demander un exemple | US-03 |
| 20 | Conserver le contexte | US-04 |
| 21 | Générer un examen | US-15 |
| 22 | Choisir la matière | US-15 |
| 23 | Choisir les chapitres | US-15 |
| 24 | Choisir la difficulté | US-15 |
| 25 | Choisir le nombre de questions | US-15 |
| 26 | Choisir le type de questions | US-15 |
| 27 | Corriger un examen | US-16 |
| 28 | Obtenir une explication des erreurs | US-16 |
| 29 | Générer un exercice | US-13 |
| 30 | Choisir la difficulté | US-13 |
| 31 | Choisir un thème | US-13 |
| 32 | Répondre à un exercice | US-14 |
| 33 | Vérifier ma réponse | US-14 |
| 34 | Obtenir un indice | US-14 |
| 35 | Obtenir la correction | US-14 |
| 36 | Reformuler la correction | US-03 |
| 37 | Enregistrer les résultats | US-17 |
| 38 | Analyser les erreurs | US-17 |
| 39 | Identifier les lacunes | US-18 |
| 40 | Mesurer le niveau par notion | US-18 |
| 41 | Détecter les lacunes récurrentes | US-17 |
| 42 | Recommander du contenu | US-19 |
| 43 | Générer un exercice ciblé | US-19 |
| 44 | Définir une date d'examen | US-28 |
| 45 | Indiquer mon temps disponible | US-28 |
| 46 | Sélectionner les matières | US-28 |
| 47 | Générer un planning | US-28 |
| 48 | Adapter le planning aux lacunes | US-30 |
| 49 | Marquer une séance comme terminée | US-30 |
| 50 | Réorganiser le planning | US-30 |
| 51 | Consulter ma progression | US-20 |
| 52 | Consulter mes scores | US-20 |
| 53 | Visualiser mes points forts | US-20 |
| 54 | Visualiser mes points faibles | US-18 |
| 55 | Consulter mon historique | US-20 |
| 56 | Voir l'évolution de mon niveau | US-20 |
| 57 | Démarrer une session orale | US-36 |
| 58 | Générer une question orale | US-36 |
| 59 | Répondre oralement | US-36 |
| 60 | Transcrire ma réponse | TT de US-31 |
| 61 | Analyser ma réponse | US-36 |
| 62 | Recevoir un feedback oral | US-36 |
| 63 | Adapter les questions | US-36 |
| 64 | Terminer une session orale | US-36 |
| 65 | Configurer le Raspberry Pi | TT de US-31 |
| 66 | Connecter le microphone | US-31 |
| 67 | Connecter le haut-parleur | US-31 |
| 68 | Connecter l'écran LCD | US-32 |
| 69 | Afficher une question sur l'écran | US-36 |
| 70 | Afficher le résultat | US-36 |
| 71 | Communiquer avec le backend | TT de US-31 |
| 72 | Démarrer automatiquement la station | TT de US-31 |
| 73 | Créer un compte | US-37 |
| 74 | Se connecter | US-37 |
| 75 | Gérer mon profil | US-39 |
| 76 | Définir mes objectifs | US-39 |
| 77 | Définir mon niveau | US-39 |
| 78 | Consulter le tableau de bord | US-20 |
| 79 | Accéder au chat | US-01 |
| 80 | Accéder aux exercices et examens | US-13 |
| 81 | Accéder au planning | US-28 |
| 82 | Consulter mes lacunes et ma progression | US-18 |
| 83 | Créer l'API de communication avec l'IA | TT de US-31 |
| 84 | Créer l'API des exercices et examens | TT de US-13 |
| 85 | Créer l'API du planning | TT de US-28 |
| 86 | Créer l'API des performances | TT de US-20 |
| 87 | Créer l'API de la station | TT de US-32 |
| 88 | Gérer les erreurs API | TT de US-05 |
| 89 | Tester les réponses de l'agent | TT de US-02 |
| 90 | Tester les examens générés | TT de US-15 |
| 91 | Tester les corrections | TT de US-16 |
| 92 | Tester l'identification des lacunes | TT de US-17 |
| 93 | Tester l'entraînement oral | TT de US-36 |
| 94 | Conteneuriser l'application | TT du socle (Docker) |
| 95 | Configurer l'environnement | TT du socle (variables d'environnement) |
| 96 | Déployer l'application | TT du socle (déploiement) |
| 97 | Configurer le Raspberry Pi | TT de US-31 |
| 98 | Documenter l'architecture | Definition of Done + wiki |
| 99 | Documenter l'installation | Definition of Done + wiki |
| 100 | Documenter l'utilisation | Definition of Done + wiki |
| 101 | Documenter les choix techniques | Definition of Done + wiki |
| 102 | Créer un rappel | US-21 |
| 103 | Consulter mes rappels | US-22 |
| 104 | Modifier un rappel | US-22 |
| 105 | Supprimer un rappel | US-22 |
| 106 | Recevoir un rappel avant un rendez-vous | US-24 |
| 107 | Personnaliser le délai du rappel | US-25 |
| 108 | Recevoir des rappels de révision | US-29 |
| 109 | Recevoir un rappel avant un examen | US-24 |
| 110 | Marquer un rappel comme terminé | US-26 |
| 111 | Reporter un rappel | US-26 |
| 112 | Choisir le canal de notification | US-25 |
| 113 | Configurer les préférences de notification | US-25 |
| 114 | Éviter les rappels en double | US-24 |
| 115 | Gérer les rappels manqués | US-27 |
| 116 | Consulter les rappels sur la station Raspberry Pi | US-32 |
| 117 | Recevoir un rappel vocal | US-34 |
| 118 | Synchroniser les rappels avec le planning | US-29 |
