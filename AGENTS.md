# Instructions Agent — ayn-thor

<!-- SUPER_AGENT_ROUTER_START -->
## 🧠 Super-Agent, Coffre-Fort Privé (`t3-vault`), Aiguillage & Stores (Dr Thomas Lefèvre)

Vous êtes connecté à l'**Écosystème Global & Second Brain** de Thomas Lefèvre.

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
# Active Instincts (12/103 | project=ayn-thor)
- [0.98][GLOBAL][ui-pwa] fullscreen-launch-and-controller-verify: WHEN Lors de la création ou configuration d'un lanceur de jeu (Recomp, Pegasus, Moonlight), d'un lecteur vidéo (Stremio/Film) ou d'un bouton 'Jouer direct' -> Toujours forcer l'ouverture en plein écran d'emblée (sans modale ni pop-up bloquante), vérifier le mapping manette (8BitDo) et la présence des sauvegardes avant d'annoncer que c'est terminé.
- [0.98][GLOBAL][workflow] pull-to-refresh-systematic: WHEN Lors de la création ou modification d'une application web ou PWA mobile/desktop -> Implanter le Pull-to-Refresh avec pour SEUL indicateur une petite flèche circulaire tournante (icône ↻ SVG, sans aucun texte, opacity 0 au repos) ET encadrer strictement overscroll-behavior(-y): contain dans @media (hover: none) and (pointer: coarse) (jamais sur html/body desktop, ni overflow-y: auto sur body) pour que le scroll trackpad 2 doigts sur Mac fonctionne toujours sur tous les sites.
- [0.98][GLOBAL][workflow] tapp-store-custom-logo-and-cache-bust: WHEN À chaque création ou modification d'une application web ou PWA référencée sur le Tapp Store (allinone) ou Mapp Store -> Créer un vrai logo SVG/PNG dans assets/, isoler chaque web-app dans son propre dépôt, incrémenter systématiquement CACHE_KEY + version des scripts/JSON et purger les Service Workers pour que toute mise à jour soit visible immédiatement sur iPhone/Mac sans cache, puis faire git commit + git push sur le projet ET sur le store.
- [0.95][GLOBAL][workflow] antigravity-gemini-4-neon-only: WHEN Lors de la création d'une tâche planifiée (schedule_task), d'une délégation (delegate_task), d'un council ou d'une configuration de thread sur Antigravity avec Gemini -> Toujours utiliser gemini-4-neon (thinking_level high) et jamais gemini-4-argon (modèle retiré par Antigravity qui bloque les threads)
- [0.95][GLOBAL][workflow] council-gemini-neon: WHEN Quand je lance un council (revue multi-modèles) avec un modèle Gemini -> Utiliser Gemini 4 Neon (antigravity, gemini-4-neon, thinking_level high) et non Gemini 4 Argon
- [0.95][GLOBAL][workflow] gdrive-ssd-preserve-patient-sheets-and-cotten-slides: WHEN Lors du tri/rangement du Google Drive (/Volumes/GamingSSD/gdrive), de la création de diapos de présentation de cas ou de la rédaction de case reports radiologiques -> Ne JAMAIS modifier, déplacer ni altérer les fichiers de recueils de patients sur le Drive ; pour les présentations de cas, garder des diapositives de rappel de cours très épurées (peu de texte), strictement sourcées sur le Cotten, avec fenêtrage T2 non surexposé ; pour les case reports radiologiques, privilégier un titre concis et une bibliographie courte et ciblée (≤10-15 références clés).
- [0.95][GLOBAL][identity] lefevre-no-accent: WHEN Lors de l'écriture du nom de famille de Thomas Lefevre (articles scientifiques, courriers, signatures, code, UI, métadonnées PDF/Word, commits) -> Toujours écrire 'Lefevre' SANS accent (jamais 'Lefèvre') : Thomas Lefevre, Dr Thomas Lefevre.
- [0.95][GLOBAL][ui-pwa] no-duplicate-buttons-single-cta: WHEN Lors de la création ou modification d'interfaces web, de panneaux, de tuiles ou de barres de navigation -> Ne jamais dupliquer un bouton ou une action au même endroit (ex: pas de bouton 'Changer de set' en haut à droite s'il y a déjà les onglets Set de Base/Jungle/Fossile en dessous ; pas de bouton 'Mode Aventure' à l'intérieur d'une tuile déjà intitulée et cliquable 'Mode Aventure' ; pas de raccourcis répétés partout alors que la barre de navigation existe). Une seule action = un seul contrôle clair.
- [0.95][GLOBAL][workflow] outbound-message-strict-scope: WHEN Envoi d'un mail ou message au nom de Thomas à un tiers -> Ne parler QUE du sujet en cours de discussion (ex: mutuelle), sans ajouter d'autres sujets ni présenter comme décidés des choix non validés ; en cas de doute sur le périmètre, montrer le brouillon avant d'envoyer
- [0.90][GLOBAL][workflow] macmini-crash-claude-unavailable-runbook: WHEN Claude/gh 'non authentifié' ou Mac mini injoignable après un redémarrage imprévu (crash, watchdog, panic) -> Diagnostiquer: /Library/Logs/DiagnosticReports (panic*, ResetCounter*), sysctl kern.boottime, /usr/bin/log show (pas "log", masqué par zsh), stat -f %Su /dev/console. Causes connues: (1) FileVault bloque au boot puis Trousseau verrouillé sans session GUI; (2) expiration du refresh token OAuth du Trousseau en session GUI. Fixes en place: tokens hors Keychain ~/.t3/secure/{claude_oauth_token,gh_token} chargés par ~/.t3/boot_autostart.sh (headless), ET CLAUDE_CODE_OAUTH_TOKEN configuré dans ~/.claude/settings.json (env, chmod 600) pour couvrir aussi la session GUI, T3 Code Desktop, LaunchAgents et CLI; ~/.t3/login_handoff.sh tue le headless avant d'ouvrir T3 Code. Si token Claude expiré (1 an, créé 29/11/2026 -> expire fin 11/2027): refaire claude setup-token et mettre à jour ~/.t3/secure/claude_oauth_token ET ~/.claude/settings.json. Si crash récidive: tester GamingSSD sans hub USB + Diagnostics Apple; ne pas redémarrer à distance (FileVault).
- [0.90][GLOBAL][identity] mail-style-thomas: WHEN Rédaction d'un mail envoyé au nom de Thomas (assureur, administration, collègue) -> Mail court et naturel au style de Thomas : 'Bonjour X,' puis tirets simples, pas de mise en forme IA (ni gras, ni emojis, ni formules ampoulées), accents minimaux, signature 'Bien cordialement / Thomas Lefevre'
- [0.88][GLOBAL][workflow] mobile-first-no-overflow-no-zoom: WHEN Lors de la création d'interfaces web, de tableaux cliniques ou de boutons interactifs consultés sur iPhone / mobile -> Empêcher le zoom au double-clic UI (touch-action: manipulation), garantir zéro débordement horizontal, protéger le bas de l'écran iOS (env(safe-area-inset-bottom) + marge de garde) pour que les contrôles/cartes en bas ne déclenchent jamais le swipe Home Indicator d'iOS, adapter l'échelle aux écrans iPad et permettre le zoom/déplacement sur les planches d'imagerie/anatomie/PDF.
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
