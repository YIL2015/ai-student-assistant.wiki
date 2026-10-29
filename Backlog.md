# Backlog

> 📋 **Le backlog vivant est dans le GitHub Project** : https://github.com/users/4B-cycle/projects/1
> Cette page en donne la vue d'ensemble ; le détail de chaque US est dans [[User Stories|User-Stories]].

## Vue d'ensemble

| Epic | Nom | US | ✅ Done | 🔍 Review | 📌 Sprint | 🗂️ Backlog | ⚠️ Sans issue |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | [Plateforme IA / Open WebUI](User-Stories#epic-1--plateforme-ia--open-webui) | 7 | 4 | 0 | 3 | 0 | 0 |
| 2 | [Gestion des cours et connaissances](User-Stories#epic-2--gestion-des-cours-et-connaissances) | 7 | 3 | 0 | 4 | 0 | 0 |
| 3 | [Assistant conversationnel](User-Stories#epic-3--assistant-conversationnel) | 6 | 2 | 2 | 2 | 0 | 0 |
| 4 | [Examens](User-Stories#epic-4--examens) | 8 | 0 | 0 | 0 | 8 | 0 |
| 5 | [Exercices](User-Stories#epic-5--exercices) | 8 | 0 | 0 | 0 | 8 | 0 |
| 6 | [Identification des lacunes](User-Stories#epic-6--identification-des-lacunes) | 7 | 0 | 0 | 0 | 7 | 0 |
| 7 | [Planificateur de révision](User-Stories#epic-7--planificateur-de-révision) | 7 | 0 | 0 | 0 | 7 | 0 |
| 8 | [Suivi de progression](User-Stories#epic-8--suivi-de-progression) | 6 | 0 | 0 | 0 | 6 | 0 |
| 9 | [Entraînement oral](User-Stories#epic-9--entraînement-oral) | 8 | 0 | 0 | 0 | 8 | 0 |
| 10 | [Station Raspberry Pi](User-Stories#epic-10--station-raspberry-pi) | 8 | 0 | 0 | 0 | 8 | 0 |
| 11 | [Utilisateurs et personnalisation](User-Stories#epic-11--utilisateurs-et-personnalisation) | 5 | 0 | 0 | 0 | 5 | 0 |
| 12 | [Interface utilisateur](User-Stories#epic-12--interface-utilisateur) | 5 | 0 | 0 | 5 | 0 | 0 |
| 13 | [Backend / API / intégration](User-Stories#epic-13--backend--api--intégration) | 6 | 0 | 0 | 6 | 0 | 0 |
| 14 | [Tests et évaluation IA](User-Stories#epic-14--tests-et-évaluation-ia) | 5 | 0 | 0 | 0 | 5 | 0 |
| 15 | [Déploiement et documentation](User-Stories#epic-15--déploiement-et-documentation) | 8 | 1 | 0 | 0 | 6 | 1 |
| 16 | [Gestion des rappels de rendez-vous et de révision](User-Stories#epic-16--gestion-des-rappels-de-rendez-vous-et-de-révision) | 17 | 0 | 0 | 0 | 10 | 7 |
| | **Total** | **118** | **10** | **2** | **20** | **78** | **8** |

*Données relevées le 29/10/2026.*

## Conventions

| Élément | Règle |
|---|---|
| Titre d'une issue | `US-20 · Conserver le contexte` (numéro de l'US, pas le numéro d'issue `#106`) |
| Tâche technique | `US-20 · TT · Stocker l'historique en base` + lien vers l'US parente |
| Champ **Task Type** | `US`, `US-TT`, `US Perso`, `TT` ou `Autre` |
| Champ **Epic** | Le numéro et le nom de l'epic (1 à 16) |
| Champ **Prior** | 1 (peu important) à 8 (indispensable) |
| Champs de temps | `Estimate hours` avant de commencer, `Real hours` à la fin, `Start date` / `End date` |
| Champ **Sprint** | Obligatoire dès que l'US quitte le Backlog |
| Assignation | Une vraie personne, jamais le compte d'équipe `4B-cycle` |
| Commits | Le message cite l'issue : `feat: historique du chat (#106)` |

## Statuts

`Backlog` → `Ready` → `In progress` → `In review` → `Done`

## Definition of Ready (une US peut entrer dans un sprint si…)

- [ ] Elle suit le [[modèle EPHEC|Modèle-de-User-Story]] (description, critères Given/When/Then, prérequis).
- [ ] Elle a une priorité, une estimation en heures et une personne assignée.
- [ ] Ses tâches techniques (TT) sont listées.

## Definition of Done (une US est Done si…)

- [ ] Tous les critères de validation passent (cas nominal **et** cas d'erreur).
- [ ] Le code est sur GitHub, relu par un autre membre, et les commits citent l'issue.
- [ ] La documentation (wiki ou README) est à jour.
- [ ] `Real hours` et `End date` sont remplis.
