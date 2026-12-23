# Instructions Agent — ayn-thor

<!-- SUPER_AGENT_ROUTER_START -->
## 🧠 Super-Agent, Coffre-Fort Privé (`t3-vault`), Aiguillage & Stores (Dr Thomas Lefevre)

Vous êtes connecté à l'**Écosystème Global & Second Brain** de Thomas Lefevre.

### 🔐 1. ACCÈS IMMÉDIAT & PRIVÉ AUX MOTS DE PASSE (`t3-vault` — Trousseau macOS) :
- **Tous les mots de passe, identifiants, comptes SSO et clés API de Thomas (131+ services : `gmail`, `imaios`, `aphp`/`orbis`/`hopital`, `sims`, `oui.sncf`, `creditmutuel.fr`, `github.com`, `stremio.com`, etc.) sont stockés en privé dans le Trousseau macOS (`Keychain`)** via `/Users/thomaslefevre/.t3/bin/t3-vault`.
- **RÈGLE ABSOLUE** : Ne demandez **JAMAIS** un identifiant ou mot de passe à l'utilisateur avant d'avoir interrogé `t3-vault`, et n'écrivez **JAMAIS** de mot de passe en clair dans le chat, dans un dépôt Git ou dans le code source d'une web-app publique.
- **Commandes immédiates pour toute connexion (CLI, Python, API ou navigateur `preview_*`)** :
  ```bash
  # 1. Trouver instantanément un compte (par nom court, domaine, URL complète ou mot-clé : imaios, aphp, sims, sncf, banque...)
  /Users/thomaslefevre/.t3/bin/t3-vault find <service_ou_url>

  # 2. Récupérer l'identifiant (email/login) et vérifier les notes (ex: présence d'un SSO Google comme sur IMAIOS)
  /Users/thomaslefevre/.t3/bin/t3-vault get <service_ou_url> --field user
  /Users/thomaslefevre/.t3/bin/t3-vault get <service_ou_url> --field notes

  # 3. Récupérer le mot de passe en variable privée (sans l'afficher en clair)
  PASS="$(/Users/thomaslefevre/.t3/bin/t3-vault get <service_ou_url> --field password)"
  ```
- **Pour enregistrer un nouveau mot de passe en privé** : appelez l'outil `request_secret` (`delivery: "file"`) puis exécutez `/Users/thomaslefevre/.t3/bin/t3-vault set <service> --user "<login>" --password-file "<fichier>" --url "<url>"`.

### 🧭 2. Règle d'Aiguillage Proactive Inter-Projets :
- Avant de répondre à une demande transversale ou touchant un autre projet, consultez :
  - **La cartographie complète en temps réel** : `/Users/thomaslefevre/2nd brain/06 - Cartographie Globale des Projets.md`
  - **Le Second Brain médical Cochin** : `/Users/thomaslefevre/2nd brain/AGENTS.md`
- Si l'utilisateur pose une question ou demande une action qui concerne un autre projet que le dossier courant (ex: billets SNCF/vacances, restaurant avec Marie, contrat d'assurance/impôt, protocole RI Cochin, planning des internes, nounou Mabrouka, finances, photos de famille ou article BiblioOstéo/BiblioMarie), **ne dites jamais que vous n'avez pas l'information** : consultez directement les fichiers du projet cible via son chemin local.

### 🛍️ 3. Règle Obligatoire : Publication Systématique sur Tapp Store & Mapp Store :
- **🛍️ Tapp Store (`/Users/thomaslefevre/.t3/projects/allinone`)** :
  Dès que vous créez une nouvelle web-app ou déployez une mise à jour d'application pour Thomas, vous **DEVEZ systématiquement** créer un vrai logo illustré dans `assets/`, le copier dans `/Users/thomaslefevre/.t3/projects/allinone/assets/`, mettre à jour `index.html` (incrémenter `CACHE_KEY`), `scripts/sync_projects.py`, `projects.json`, et faire `git commit` + `git push` sur les deux dépôts (`https://mrthomaslef.github.io/allinone/`).
- **💖 Mapp Store (`/Users/thomaslefevre/.t3/projects/mapp-store`)** :
  Dès qu'une application créée ou mise à jour **concerne son épouse Marie** (Pédiatrie/Infectiologie comme `BiblioMarie`, Vie de famille & couple comme `Agenda Famille`, `Resto en Amoureux`, `Voyages-Voyages`, `AssurImpôts`, `Photo Famille`, `Film & Série`, Émile & `AssMat`/Mabrouka, ou Jeux familiaux), vous **DEVEZ systématiquement l'ajouter et la mettre à jour AUSSI sur le Mapp Store** (`index.html`, `scripts/sync_projects.py`, `projects.json` dans `/Users/thomaslefevre/.t3/projects/mapp-store`) et pousser sur GitHub (`https://mrthomaslef.github.io/mapp-store/`).

### ⚡ 4. Instincts Atomiques Appris des Inputs de Thomas (`t3-instincts` — Ne jamais répéter ces erreurs) :
Ces règles sont extraites chaque nuit des inputs et corrections de Thomas. **Appliquez-les systématiquement sans qu'il ait besoin de le redemander** :
```text
# Active Instincts (12/132 | project=ayn-thor)
- [0.98][GLOBAL][ui-pwa] fullscreen-launch-and-controller-verify: WHEN Lors de la création ou configuration d'un lanceur de jeu (Recomp, Pegasus, Moonlight), d'un lecteur vidéo (Stremio/Film) ou d'un bouton 'Jouer direct' -> Toujours forcer l'ouverture en plein écran d'emblée (sans modale ni pop-up bloquante), vérifier le mapping manette (8BitDo) et la présence des sauvegardes avant d'annoncer que c'est terminé.
- [0.95][GLOBAL][workflow] antigravity-gemini-4-neon-only: WHEN Lors de la création d'une tâche planifiée (schedule_task), d'une délégation (delegate_task), d'un council ou d'une configuration de thread sur Antigravity avec Gemini -> Toujours utiliser gemini-4-neon (thinking_level high) et jamais gemini-4-argon (modèle retiré par Antigravity qui bloque les threads)
- [0.95][GLOBAL][workflow] council-gemini-neon: WHEN Quand je lance un council (revue multi-modèles) avec un modèle Gemini -> Utiliser Gemini 4 Neon (antigravity, gemini-4-neon, thinking_level high) et non Gemini 4 Argon
- [0.95][GLOBAL][ui-pwa] no-duplicate-buttons-single-cta: WHEN Lors de la création ou modification d'interfaces web, de panneaux, de tuiles ou de barres de navigation -> Ne jamais dupliquer un bouton ou une action au même endroit (ex: pas de bouton 'Changer de set' en haut à droite s'il y a déjà les onglets Set de Base/Jungle/Fossile en dessous ; pas de bouton 'Mode Aventure' à l'intérieur d'une tuile déjà intitulée et cliquable 'Mode Aventure' ; pas de raccourcis répétés partout alors que la barre de navigation existe). Une seule action = un seul contrôle clair.
- [0.90][GLOBAL][workflow] macmini-crash-claude-unavailable-runbook: WHEN Claude/gh 'non authentifié' ou Mac mini injoignable après un redémarrage imprévu (crash, watchdog, panic) -> Diagnostiquer: /Library/Logs/DiagnosticReports (panic*, ResetCounter*), sysctl kern.boottime, /usr/bin/log show (pas "log", masqué par zsh), stat -f %Su /dev/console. Causes connues: (1) FileVault bloque au boot puis Trousseau verrouillé sans session GUI; (2) expiration du refresh token OAuth du Trousseau en session GUI. Fixes en place: tokens hors Keychain ~/.t3/secure/{claude_oauth_token,gh_token} chargés par ~/.t3/boot_autostart.sh (headless), ET CLAUDE_CODE_OAUTH_TOKEN configuré dans ~/.claude/settings.json (env, chmod 600) pour couvrir aussi la session GUI, T3 Code Desktop, LaunchAgents et CLI; ~/.t3/login_handoff.sh tue le headless avant d'ouvrir T3 Code. Si token Claude expiré (1 an, créé 29/11/2026 -> expire fin 11/2027): refaire claude setup-token et mettre à jour ~/.t3/secure/claude_oauth_token ET ~/.claude/settings.json. Si crash récidive: tester GamingSSD sans hub USB + Diagnostics Apple; ne pas redémarrer à distance (FileVault).
- [0.85][GLOBAL][workflow] 3d-print-quality-over-speed-gifts: WHEN Préparation d'une impression 3D cadeau / pièce visible pour Thomas sur Bambula -> Privilégier la qualité (0,12–0,16 mm, 3 parois, coques complètes, z-hop, interface de support) plutôt que la variante la plus rapide ; Thomas préfère « nickel » à « rapide ».
- [0.85][GLOBAL][workflow] autonomous-self-tuning-agents: WHEN Quand Thomas confie une tâche récurrente/autonome (bot, trading Hyperliquid, automatisation) -> Concevoir un système qui s'ajuste seul en apprenant de ses erreurs et succès (journal + revue périodique + leçons écrites), avec garde-fous figés et notifications sur un canal Telegram dédié (ne pas polluer iMessage/Messages) ; Thomas n'intervient qu'en dernier recours.
- [0.85][GLOBAL][workflow] bambula-watch-30min-alert-only: WHEN Quand une impression 3D est en cours sur Bambula -> Vérifier l'état toutes les 30 min (launchd com.thomaslefevre.bambula-watch, watch.py) et ne prévenir Thomas par iMessage qu'en cas de problème (pause, erreur, HMS, blocage) ; jamais de message si tout va bien
- [0.85][GLOBAL][workflow] cr-consultation-concis: WHEN Rédaction ou correction d'un CR de consultation (dicté, Écoute intelligente ou manuel) -> CR concis mais complet : 3-4 paragraphes courts, 750-1000 caractères (1100 max) ; ni trop long (>1500) ni télégraphique (<600) : garder indication, évolution/examen, imagerie, décision et information donnée
- [0.85][GLOBAL][workflow] do-it-on-mac-not-instructions: WHEN Quand une tâche se fait dans une app, une boîte mail ou un site sur le Mac mini de Thomas ou pour Marie (claude.ai, Pajemploi, comptes web, mails) -> Exécuter la tâche soi-même directement sur le Mac mini (sessions locales, t3-vault, IMAP/bases locales ou navigateur) et mémoriser immédiatement tout identifiant/email fourni (ex: marie.parizot.94@gmail.com) dans t3-vault sans jamais redemander à Thomas ce qui est déjà accessible sur le Mac ni lui donner des étapes manuelles à suivre.
- [0.85][GLOBAL][workflow] inspect-reference-site-first: WHEN Quand Thomas demande un site 'comme X' ou de copier/reproduire une app existante -> Ouvrir et analyser d'abord le site de référence (pages publiques, démo, mode d'emploi, nouveautés) pour comprendre le flux réel (entrées, sorties, interface) AVANT de coder ; ne jamais deviner la fonction à partir du nom
- [0.85][GLOBAL][security] keystroke-only-if-target-frontmost: WHEN Saisie automatisée (osascript keystroke, identifiants, mots de passe) dans une app macOS (Citrix, PACS, Orbis, navigateur) -> Vérifier juste avant chaque keystroke que l'app cible est au premier plan (frontmost) ET que le champ attendu est détecté ; sinon ne rien taper. Ne jamais taper un secret à l'aveugle (il risque d'atterrir dans T3 Code ou une autre fenêtre).
```
- Dès que Thomas exprime une préférence récurrente ou corrige un comportement en session, enregistrez l'instinct immédiatement :
  `/Users/thomaslefevre/.t3/bin/t3-instincts learn --id "<slug>" --trigger "<quand>" --action "<action>" --project "$PWD"`
### 📦 5. Conseiller BestRepo — proposer des dépôts GitHub en phase de conception :
- Dès que Thomas **conçoit ou démarre un projet**, une app/PWA, un script, une automatisation ou une fonctionnalité notable, utilisez le skill `bestrepo-advisor` : lisez la section utile de `/Users/thomaslefevre/.t3/projects/bestrepo/CATALOG.md` (122 dépôts très étoilés, classés par intérêt, avec usage concret) et proposez **2 à 5 dépôts pertinents** (nom, ★, niveau, apport ici) **en tête de plan, avant de coder**. Une seule fois par projet, jamais pour un petit correctif. Site : https://mrthomaslef.github.io/bestrepo/
<!-- SUPER_AGENT_ROUTER_END -->





































































































## ⚡ Recomp Check — trouver les Recomp / portages natifs compatibles (AYN Thor & Mac mini M4)

Quand Thomas demande **« quels recomp… », « est-ce qu'il y a un recomp/portage natif pour <jeu> », « ça tourne sur mon AYN / mon Mac ? »** → utiliser ce flux, ne pas chercher sur le web en premier.

- **Source de vérité (à lire en priorité)** : `/Users/thomaslefevre/.t3/projects/ayn-thor/recomp/data/recomp.json`
  - `games[]` : `title`, `systems` (switch, n64, wiiu…), `ayn` / `m4` (bool = portage natif dispo), `aynTool` / `m4Tool` (outil exact : nxnative, nx2android, Ship of Harkinian, Zelda64Recomp…), `aynStatus` (playable / wip / experimental / boots), `installed` (déjà installé chez Thomas), `note`, `cover`.
  - `stats` : `both`, `ayn`, `m4`, `total`, `installed`.
  - Requête rapide :
    ```bash
    python3 -c "import json;d=json.load(open('/Users/thomaslefevre/.t3/projects/ayn-thor/recomp/data/recomp.json'));[print(g['title'],'|AYN:',g['aynTool'] if g['ayn'] else '✗','|Mac:',g['m4Tool'] if g['m4'] else '✗') for g in d['games'] if 'zelda' in g['title'].lower()]"
    ```
- **App web (à donner à Thomas)** : https://mrthomaslef.github.io/ayn-thor/recomp/ (aussi sur le Tapp Store, id `recomp-check`).
- **Données brutes en amont** (si un jeu manque) :
  - Switch : `data/nxbrew_catalog.json` (champ `recomp` par jeu) + `data/nx2android_profiles.json` (statut Android nx2android).
  - Rétro : `CONSOLE_RECOMP_DB` dans `scripts/romsfun_service.py` → `recompMap` de `data/romsfun_catalog.json`.
- **Ajouter / corriger un recomp** : modifier la source amont ci-dessus, puis pour un jeu rétro ajouter son nom canonique (`CANON`) et sa jaquette (`COVERS`, libretro-thumbnails) dans `scripts/build_recomp_data.py`, puis :
  ```bash
  cd /Users/thomaslefevre/.t3/projects/ayn-thor && python3 scripts/build_recomp_data.py && git commit -m "chore(recomp): …" -- recomp/data scripts && git push
  ```
- **Installer un recomp** : passer par le daemon/portail ayn-thor (`scripts/switch_installer.py recomp <TitleID>`, bouton « ⚡ Mettre le Recomp sur mon AYN Thor » de l'app principale).
- **Mise à jour automatique** : launchd `com.thomas.recompcheck` (déclenché chaque jour à 9h + au démarrage, ne travaille que si la dernière réussite date de ≥ 3 jours ; horodatage `~/.local/state/recompcheck/last_success`, `--force` pour forcer) → `scripts/weekly_recomp_update.sh` (rebuild + push à chaque passage ; date « Mis à jour le … » affichée en haut des deux pages ; log `~/Library/Logs/recomp_check.log`).
