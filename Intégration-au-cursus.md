# Intégration au cursus

## Dans quel cours l'agent est-il utilisé ?

L'assistant est **général** pour l'organisation (rappels, Moodle) et **spécialisé par cours** pour l'apprentissage. Chaque cours a son propre modèle dans Open WebUI, avec son prompt et ses supports.

| Cours | État |
|---|---|
| **Électronique 1 (cours pilote)** | ✅ Prompt et 2 PDF en place |
| Réseau | ⏳ Deuxième cours possible, si le groupe le valide |

> ❓ L'ancienne page parlait uniquement du **cours de réseau**, alors que l'assistant configuré est un tuteur d'**électronique**. Le groupe doit trancher (voir [[Améliorations proposées|Améliorations-proposées]]).

L'agent **complète** le cours et ne remplace pas l'enseignant : il guide, il ne donne pas les réponses.

## Compétences de la formation mobilisées

| Compétence | Utilisation dans le projet |
|---|---|
| Intelligence artificielle | LLM, prompt pédagogique, RAG et embeddings, appel d'outils (MCP) |
| Programmation | Serveur MCP en Python, backend API, script du robot |
| Réseau | Communication robot ↔ serveur en Wi-Fi, réseaux Docker, isolation (VLAN, pare-feu), HTTPS |
| Bases de données | PostgreSQL : rappels, agendas, difficultés, progression |
| Développement web | Open WebUI, API REST documentée |
| Électronique | Raspberry Pi : micro, haut-parleur, écran, LEDs |
| Sécurité | Gestion des secrets, authentification, protection SSRF, RGPD |
| Gestion de projet | Scrum, GitHub Project, User Stories au format EPHEC |
| Git / GitHub | Branches, revues, commits liés aux issues |
