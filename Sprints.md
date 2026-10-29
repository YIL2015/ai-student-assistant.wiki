# Sprints

| Sprint | Dates | Objectif | État |
|---|---|---|---|
| Sprint 1 | → 05/10 | Analyse : description, backlog, epics | ✅ |
| Sprint 2 | 06/10 → 19/10 | Socle IA : Open WebUI, LLM, comportement pédagogique, supports | ✅ terminé (à clôturer) |
| Sprint 3 | 20/10 → 11/11 | *(proposition ci-dessous)* | 🔄 en cours, **mais vide dans le Project** |
| Sprint 4 | 11/11 → 25/11 | À planifier | ⏳ |
| Sprint 5 | 25/11 → 09/12 | À planifier | ⏳ |

---

## Sprint 2 — bilan

**Objectif :** avoir un assistant pédagogique utilisable dans Open WebUI avec les supports du cours.

| Résultat | US |
|---|---|
| ✅ Done (9) | US-01, US-02, US-03, US-04, US-08, US-10, US-11, US-19, US-20 |
| ✅ Done hors sprint | US-97 (Raspberry Pi configuré) |
| 🔍 In review (2) | US-15, US-16 |
| ↪️ Non terminées (20) | US-05, 06, 07, 09, 12, 13, 14, 17, 18, 78 à 88 |

**Rétrospective proposée**
- 👍 Le socle fonctionne : Open WebUI, le LLM et le prompt pédagogique sont en place.
- 👎 Trop d'US engagées (31) pour 2 semaines ; 14 US n'avaient pas de responsable.
- 🔧 Action : n'engager que des US **assignées et estimées** (voir la Definition of Ready dans [[Backlog]]).

---

## Sprint 3 — proposition

**Objectif :** un assistant qui **cite ses sources**, **gère les rappels** (manuels + Moodle) et parle à un **vrai backend**.

| Priorité | US | Pourquoi maintenant |
|---|---|---|
| 1 | US-15, US-16 (finir la review) | Presque finies |
| 2 | US-05, US-07 | Erreurs et hors-sujet : visibles en démo |
| 3 | US-13, US-14 | RAG : rechercher et citer les sources |
| 4 | US-83, US-88 | API IA + gestion des erreurs : base du backend |
| 5 | US-102, US-103, US-106, US-114 | Rappels : le prototype MCP existe déjà |
| 6 | US-99 | Documenter l'installation (pour les professeurs) |

Les autres US non terminées retournent dans le Backlog et seront revues au Sprint 4.
