# Sécurité

| Risque | Mesure en place | À faire |
|---|---|---|
| L'IA fait les devoirs à la place de l'étudiant | Règles 1-5 et 25 du prompt | Tests P1 et P4 à chaque changement de prompt |
| Fuite de clés (LLM, Open WebUI) | Clés dans des variables d'environnement | Fichier `.env.example` sans valeurs ; `.env` dans `.gitignore` |
| URL Moodle personnelle (donne accès au calendrier) | Jamais répétée par l'IA (règle 37) ; seul l'hôte `moodle.ephec.be` est accepté (anti-SSRF) | Chiffrer l'URL en base |
| Notifications lisibles par d'autres | Sujet ntfy aléatoire et secret par étudiant | Serveur ntfy propre si le groupe le décide |
| Tous les étudiants vus comme « étudiant 1 » | — | Activer `ENABLE_FORWARD_USER_INFO_HEADERS` (en attente de validation) |
| Serveur MCP ouvert sans authentification | Accessible seulement en local | Ajouter une clé (Bearer) avant `oui.ephec.be` |
| Capacités dangereuses du modèle | Terminal, interpréteur de code, recherche web et génération d'images désactivés | — |
| Données personnelles | L'IA ne demande ni nom, ni matricule, ni adresse (règle 27) | Page RGPD courte |
| Robot sur le réseau | — | Réseau séparé (VLAN) pour le robot, pare-feu |
