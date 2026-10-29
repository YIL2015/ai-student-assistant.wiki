# Backlog (proposition)

> 📋 Le backlog vivant est dans le **GitHub Project** : https://github.com/users/4B-cycle/projects/1
> Cette page présente le **backlog réorganisé** proposé au groupe. Le pourquoi est expliqué dans [[Analyse du backlog|Analyse-du-backlog]] ; l'ancien backlog reste consultable dans [[Backlog actuel|Backlog-actuel]].

## En chiffres

| | Avant | Proposé |
|---|---:|---:|
| Epics | 16 | **9** |
| User Stories | 118 | **40** |
| dont MVP (Sprints 3 à 5) | — | **25** |
| US techniques (« en tant que développeur… ») | 26 | **0** (devenues des TT) |

## Epics

| Epic | Objectif pour l'utilisateur | US | MVP |
|---|---|---|---:|
| **1. Tuteur pédagogique** | L'étudiant comprend par lui-même grâce à un tuteur qui guide au lieu de donner la réponse. | [US-01](User-Stories#us-01), [US-02](User-Stories#us-02), [US-03](User-Stories#us-03), [US-04](User-Stories#us-04), [US-05](User-Stories#us-05), [US-06](User-Stories#us-06), [US-07](User-Stories#us-07) | 7 |
| **2. Supports de cours (RAG)** | Les réponses s'appuient sur les supports du professeur et citent leurs sources. | [US-08](User-Stories#us-08), [US-09](User-Stories#us-09), [US-10](User-Stories#us-10), [US-11](User-Stories#us-11), [US-12](User-Stories#us-12) | 5 |
| **3. Exercices et examens blancs** | L'étudiant s'entraîne au bon niveau, avec indices puis correction. | [US-13](User-Stories#us-13), [US-14](User-Stories#us-14), [US-15](User-Stories#us-15), [US-16](User-Stories#us-16) | 2 |
| **4. Lacunes et progression** | L'assistant retient les difficultés et aide à les travailler. | [US-17](User-Stories#us-17), [US-18](User-Stories#us-18), [US-19](User-Stories#us-19), [US-20](User-Stories#us-20) | 2 |
| **5. Rappels et deadlines** | L'étudiant ne rate plus aucune échéance (rappels manuels + Moodle + notifications). | [US-21](User-Stories#us-21), [US-22](User-Stories#us-22), [US-23](User-Stories#us-23), [US-24](User-Stories#us-24), [US-25](User-Stories#us-25), [US-26](User-Stories#us-26), [US-27](User-Stories#us-27) | 4 |
| **6. Planning de révision** | L'étudiant reçoit un planning réaliste avant ses examens. | [US-28](User-Stories#us-28), [US-29](User-Stories#us-29), [US-30](User-Stories#us-30) | 0 |
| **7. Robot Raspberry Pi** | L'étudiant interagit avec l'agent par la voix et un objet physique. | [US-31](User-Stories#us-31), [US-32](User-Stories#us-32), [US-33](User-Stories#us-33), [US-34](User-Stories#us-34), [US-35](User-Stories#us-35) | 3 |
| **8. Entraînement oral** | L'étudiant s'entraîne à l'oral avec un feedback. | [US-36](User-Stories#us-36) | 0 |
| **9. Comptes, personnalisation et sécurité** | Chaque étudiant a ses propres données, protégées. | [US-37](User-Stories#us-37), [US-38](User-Stories#us-38), [US-39](User-Stories#us-39), [US-40](User-Stories#us-40) | 2 |

## MVP : ce qu'on montre à la fin du quadrimestre

> Un étudiant pose ses questions au tuteur (par écrit ou au robot), qui le guide sans donner la réponse en s'appuyant sur le cours, lui propose des exercices, retient ses difficultés et le prévient avant chacune de ses deadlines Moodle.

| Sprint | US |
|---|---|
| Sprint 3 (20/10 → 11/11) | [US-01](User-Stories#us-01), [US-02](User-Stories#us-02), [US-03](User-Stories#us-03), [US-05](User-Stories#us-05), [US-06](User-Stories#us-06), [US-10](User-Stories#us-10), [US-11](User-Stories#us-11), [US-21](User-Stories#us-21), [US-22](User-Stories#us-22) |
| Sprint 4 (11/11 → 25/11) | [US-12](User-Stories#us-12), [US-13](User-Stories#us-13), [US-14](User-Stories#us-14), [US-17](User-Stories#us-17), [US-23](User-Stories#us-23), [US-24](User-Stories#us-24), [US-31](User-Stories#us-31), [US-37](User-Stories#us-37), [US-38](User-Stories#us-38) |
| Sprint 5 (25/11 → 09/12) | [US-07](User-Stories#us-07), [US-08](User-Stories#us-08), [US-09](User-Stories#us-09), [US-18](User-Stories#us-18), [US-32](User-Stories#us-32), [US-33](User-Stories#us-33) |

## Conventions

| Élément | Règle |
|---|---|
| Titre d'une issue US | `US-21 · Créer un rappel en le disant` |
| Titre d'une tâche technique | `US-21 · TT · Route POST /rappels` + lien vers l'US parente |
| Une US | Toujours du point de vue d'une personne (étudiant, administrateur), jamais « en tant que système » |
| Une TT | Le travail technique pour réaliser une US (API, câblage, test, Docker…) |
| Champ **Task Type** | `US`, `US-TT`, `US Perso`, `TT` ou `Autre` |
| Champ **Prior** | MVP : 8 (indispensable) à 5 · Plus tard : 3 à 1. Pas tout à 8 ! |
| Champs de temps | `Estimate hours` avant de commencer, `Real hours` à la fin |
| Assignation | Une vraie personne, jamais le compte `4B-cycle` |
| Commits | Citent l'issue : `feat: rappels Moodle (#202)` |

## Statuts

`Backlog` → `Ready` → `In progress` → `In review` → `Done`

## Definition of Ready (une US peut entrer dans un sprint si…)

- [ ] Elle suit le [[modèle EPHEC|Modèle-de-User-Story]] avec des critères Given/When/Then (cas nominal + cas d'erreur).
- [ ] Elle a une priorité, une estimation en heures et une personne assignée.
- [ ] Ses tâches techniques (TT) sont créées et liées.

## Definition of Done (une US est Done si…)

- [ ] Tous ses critères de validation passent.
- [ ] Ses TT sont fermées ; le code est sur GitHub, relu par un autre membre.
- [ ] Les tests correspondants sont écrits (remplace les anciennes US de l'epic 14).
- [ ] Le wiki est à jour : installation, utilisation, choix techniques (remplace les anciennes US 98 à 101).
- [ ] `Real hours` et `End date` sont remplis.
