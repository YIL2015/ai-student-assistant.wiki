# Modèle de User Story

Chaque issue « US » du GitHub Project suit ce modèle (format demandé par l'EPHEC). On le copie dans le corps de l'issue.

```markdown
# USxx – Titre

## 1. Description
En tant que <rôle>, je veux <action> afin de <bénéfice>.

## 2. Maquettes
<capture d'écran, schéma ou « non applicable »>

## 3. Critères de validation
**Cas nominal**
- Given <contexte> When <action> Then <résultat attendu>

**Cas d'erreur**
- Given <contexte> When <action> Then <message / comportement attendu>

## 4. Prérequis et dépendances
- US-xx (doit être Done avant)

## 5. Infos techniques utiles
<API, librairie, fichier, configuration…>

## 6. Liste des tâches techniques
- [ ] TT1 – …  (estimation : x h)
- [ ] TT2 – …
```

---

## Exemple 1 — US01 – Intégrer Open WebUI

### 1. Description
En tant que **développeur**, je veux intégrer **Open WebUI** au projet afin de disposer d'une interface d'interaction avec le modèle IA, sans devoir coder un front-end.

### 2. Maquettes
Interface Open WebUI : liste des modèles à gauche, chat au centre, modèle « Assistant Etudiant » sélectionné.

### 3. Critères de validation
**Cas nominal**
- **Given** Docker est lancé, **When** je démarre le conteneur `open-webui`, **Then** l'interface répond sur `http://localhost:3000`.
- **Given** je suis connecté en admin, **When** je choisis le modèle « Assistant Etudiant » et j'écris « Bonjour », **Then** je reçois une réponse en français.
- **Given** le conteneur est redémarré, **When** je me reconnecte, **Then** mes conversations et réglages sont toujours là (volume Docker).

**Cas d'erreur**
- **Given** le port 3000 est déjà utilisé, **When** je lance le conteneur, **Then** Docker affiche une erreur claire et la doc indique comment changer de port.
- **Given** la clé du LLM est invalide, **When** j'envoie un message, **Then** un message d'erreur compréhensible s'affiche (lien avec US-05).

### 4. Prérequis et dépendances
- Docker Desktop installé.
- Bloque : US-02 (connexion du LLM), US-03, US-04.

### 5. Infos techniques utiles
- Image `ghcr.io/open-webui/open-webui`, port `3000:8080`, volume `open-webui`.
- Version cible à **fixer** (pas `:main`) pour que tout le monde ait la même.
- Ensuite : reproduire la configuration sur `oui.ephec.be`.

### 6. Liste des tâches techniques
- [ ] TT1 – Lancer Open WebUI en Docker avec un volume (1 h)
- [ ] TT2 – Créer le compte admin et désactiver l'inscription libre (0,5 h)
- [ ] TT3 – Documenter l'installation dans [[Installation et utilisation|Installation-et-utilisation]] (1 h)
- [ ] TT4 – Tester les critères ci-dessus et cocher la DoD (0,5 h)

---

## Exemple 2 — US106 – Recevoir un rappel avant une échéance Moodle

### 1. Description
En tant qu'**étudiant**, je veux recevoir une **notification sur mon téléphone avant chaque deadline Moodle** afin de ne plus oublier de remise, sans devoir encoder mes rappels à la main.

### 2. Maquettes
Notification ntfy : « ⏰ Rapport labo diodes — Dans 1 jour : le 05/11 à 23:59. »

### 3. Critères de validation
**Cas nominal**
- **Given** j'ai donné mon URL de calendrier Moodle à l'assistant, **When** la synchronisation tourne, **Then** chaque devoir des 60 prochains jours devient un rappel marqué « (Moodle) ».
- **Given** un devoir est dans moins de 72 h, **When** la boucle de fond passe, **Then** je reçois **une** notification « Dans 3 jours ».
- **Given** j'ai déjà reçu la notification « 72 h », **When** il reste moins de 24 h, **Then** je reçois une nouvelle notification « Dans 1 jour », puis une dernière à 2 h.
- **Given** le professeur déplace la date sur Moodle, **When** la synchro passe, **Then** le rappel est mis à jour et les paliers recommencent.

**Cas d'erreur**
- **Given** je donne une URL qui n'est pas `https://moodle.ephec.be/...`, **When** l'assistant appelle `connecter_moodle`, **Then** il refuse et m'explique où trouver la bonne URL.
- **Given** Moodle ne répond pas, **When** la synchro échoue, **Then** les rappels existants sont gardés et l'erreur est journalisée (pas de crash).
- **Given** la boucle passe deux fois dans le même palier, **Then** je ne reçois **pas** de doublon.

### 4. Prérequis et dépendances
- US-102 (créer un rappel), US-103 (consulter mes rappels).
- Routes backend `PATCH /rappels/{id}`, `GET/PUT /agenda`, `GET /agendas`.
- Décision du groupe sur le canal de notification (US-112).

### 5. Infos techniques utiles
- Moodle → *Calendrier* → *Exporter* → « Tous les événements » + « Les 60 prochains jours » → **URL du calendrier** (secrète).
- Librairie `icalendar` ; ntfy = un POST JSON `{topic, title, message}` sur `https://ntfy.sh`.
- Variables : `AGENDA_SYNC_MINUTES=15`, `RAPPEL_PALIERS_HEURES=72,24,2`.

### 6. Liste des tâches techniques
- [x] TT1 – Lire le fichier iCal et filtrer les 60 prochains jours (prototype fait)
- [x] TT2 – Synchroniser : ajouter / modifier / supprimer sans doublon (prototype fait)
- [x] TT3 – Notifications par paliers avec `palier_notifie` (prototype fait)
- [ ] TT4 – Implémenter les routes dans le vrai backend
- [ ] TT5 – Transmettre l'identité de l'étudiant (un agenda par personne)
- [ ] TT6 – Tests avec le vrai backend + documentation
