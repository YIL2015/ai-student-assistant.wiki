# Améliorations proposées pour T3042-projet-integration

Cette liste relève ce qui pose problème dans le dépôt de l'équipe ([4B-cycle/T3042-projet-integration](https://github.com/4B-cycle/T3042-projet-integration)) et propose une correction pour chaque point. **Rien n'a été modifié dans le dépôt de l'équipe** : tout reste à valider en groupe.

Les numéros d'US cités ici sont ceux du [[Backlog actuel|Backlog-actuel]].

Légende : 🔴 visible tout de suite par les professeurs · 🟠 important · 🟢 confort

## A. Contradictions à trancher (décision du groupe)

| # | Contradiction | Où | Proposition |
|---|---|---|---|
| A1 🔴 | Le wiki compte **68 US / 14 epics**, alors que le backlog (docx + Project) en compte **118 / 16 epics** | `Wiki.md` vs `EPIC 1.docx` | Une seule source : le GitHub Project. Le wiki affiche la vue d'ensemble générée → [[Backlog]] |
| A2 🔴 | Page Intégration = **cours de réseau** ; assistant configuré = **tuteur d'Électronique 1** ; description = **assistant général** | `4.Intégration.md`, Open WebUI, `Descriptif-du-projet.md` | Assistant général pour l'organisation + un modèle par cours ; Électronique 1 = cours pilote → [[Intégration au cursus|Intégration-au-cursus]] |
| A3 🟠 | US-02 « Connecter **DeepSeek** » est Done, mais le modèle utilisé est **Mistral Small 2503 (Azure)** | Issue #82 | Renommer « Connecter le LLM » et noter le choix dans [[Choix techniques|Choix-techniques]] |
| A4 🟠 | La description parle d'un **serveur Linux**, alors que le projet n'en a pas | `CLAUDE.md`, description | Remplacer par « Docker sur nos PC, puis `oui.ephec.be` » |
| A5 🟠 | Canal de notification (ntfy) et paliers 72/24/2 h choisis pendant le prototypage, sans vote | Serveur MCP | À valider en réunion (US-112) |
| A6 🟠 | Toutes les personnes sont vues comme le même étudiant par le serveur MCP | Configuration Open WebUI | Activer la transmission de l'identité (en attente) |

## B. GitHub Project (backlog)

| # | Problème | Proposition |
|---|---|---|
| B1 🔴 | Le lien du wiki pointe vers `/projects/1/settings` (page réservée aux admins) | Lien vers `/projects/1` |
| B2 🔴 | Le Sprint 2 est fini (19/10), mais **20 US** sont encore « Sprint Backlog » ; le **Sprint 3 est vide** alors qu'il est en cours | Clôturer le Sprint 2, planifier le Sprint 3 → [[Sprints]] |
| B3 🟠 | Le Sprint 3 dure 22 jours, les autres 14 | Aligner sur 2 semaines ou expliquer pourquoi |
| B4 🟠 | US-97 est Done **sans sprint** | La rattacher au Sprint 2 |
| B5 🟠 | US-13 et US-14 sont assignées au compte d'équipe `4B-cycle` | Assigner une vraie personne |
| B6 🟠 | 14 US engagées au Sprint 2 sans responsable (US-09, 12, 17, 18, 78-87) | Règle : pas d'US dans un sprint sans responsable (Definition of Ready) |
| B7 🟠 | Champs **Estimate hours / Real hours / Start / End date** vides | Les remplir au minimum pour les US des sprints |
| B8 🟠 | US-99 et US-112 à 118 n'ont **pas d'issue** | Les créer |
| B9 🟢 | Pas de labels ni de milestones | Labels `epic-1`…`epic-16`, `US`, `TT` ; un milestone par sprint |

## C. Issues

| # | Problème | Proposition |
|---|---|---|
| C1 🔴 | 207 issues pour 118 US : **≈ 88 doublons ou orphelines** (dont une issue « test ») | Fermer les doublons en « not planned » avec un commentaire « doublon de #… » |
| C2 🟠 | Titres avec suffixe `#N` qui ne correspond ni au n° d'issue ni au n° d'US | Format `US-20 · Conserver le contexte` |
| C3 🔴 | Le corps des issues tient en une phrase | Modèle EPHEC complet, au moins pour les US des sprints → [[Modèle de User Story|Modèle-de-User-Story]] |
| C4 🟠 | Pas encore d'US personnelle détaillée par membre | Une US `US Perso` par personne → [[Équipe]] |
| C5 🟢 | Pas de modèle d'issue | Ajouter `.github/ISSUE_TEMPLATE/user-story.md` avec le modèle |

## D. Wiki

| # | Problème | Proposition |
|---|---|---|
| D1 🔴 | Page d'accueil par défaut (« Welcome to the … wiki! ») | Accueil avec un tableau « Je veux… → Page » → [[Home]] |
| D2 🔴 | Pas de menu latéral : les pages sont difficiles à trouver | `_Sidebar` → voir le menu de ce wiki |
| D3 🟠 | « Partie 3 Backlog » existe, mais il n'y a ni partie 1 ni partie 2 ; noms de pages incohérents (`Wiki`, `4.Intégration`) | Pages nommées par leur contenu, ordre donné par le menu |
| D4 🟠 | La page Intégration est en **HTML brut** (difficile à modifier) | Réécrite en Markdown |
| D5 🔴 | Manquent : personas, contraintes, architecture, choix techniques, installation, tests, sprints, équipe | Pages créées dans cette proposition |

## E. Dépôt (code)

| # | Problème | Proposition |
|---|---|---|
| E1 🔴 | Dépôt **vide** : aucun code, aucun README | README + dossiers `mcp-server/`, `backend/`, `robot/`, `docs/` |
| E2 🟠 | Commits non liés aux issues | Messages du type `feat: rappels Moodle (#202)` |
| E3 🟠 | Secrets | `.gitignore` (`.env`, `.venv`, `__pycache__`) + `.env.example` |
| E4 🟢 | Pas de branche protégée | `main` protégée, merge par Pull Request relue |

## F. Contenu des epics et des US

| # | Problème | Proposition |
|---|---|---|
| F1 🔴 | 118 US pour environ 3 sprints restants ; presque tout le Sprint 2 en priorité 8 | MVP de 25 US → [[Backlog]] |
| F2 🔴 | 26 US techniques (« en tant que développeur / système ») | Devenues des TT ou des critères de la Definition of Done |
| F3 🟠 | Doublons (US-65 = US-97, etc.) et epics 6 et 8 qui se recoupent | 16 epics → 9, 118 US → 40 |
| F4 🟠 | Import Moodle, LEDs, sécurité, identité absents du backlog | 6 nouvelles US |
| F5 🟠 | US sans critères testables | Given/When/Then + cas d'erreur pour chaque US du MVP → [[User Stories|User-Stories]] |

Détail et correspondance ancienne → nouvelle US : [[Analyse du backlog|Analyse-du-backlog]].

## Ordre conseillé

1. 🔴 Points visibles : D1, D2, B1, B2, C1, E1, A1, A2, F1 (environ 1 soirée à 2).
2. 🟠 Qualité du backlog : F2 à F5, C2, C3, B4 à B8.
3. 🟢 Confort : B9, C5, E4.
