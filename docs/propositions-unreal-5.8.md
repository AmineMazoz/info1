# Simulateur de drone offline sur Unreal Engine 5.8 — compatibilités vérifiées et propositions

> Date : 18 décembre 2026. Complète `simulateur-drone-offline.md`. Ce document remplace le choix « Godot » de l'étude initiale, puisque tu as déjà **Unreal Engine 5.8**.
> Toutes les affirmations marquées ✅ viennent de la **documentation officielle lue aujourd'hui** (liens en fin de document). Ce qui n'a pas pu être confirmé est marqué ⚠️.

---

## 1. Ta machine face aux exigences officielles d'Unreal 5.8

| Élément | Exigence Epic (UE 5.8) | Ton PC (Dell Precision 14") | Verdict |
|---|---|---|---|
| OS | Windows 11 recommandé ; minimum Windows 10 22H2 64 bits | à confirmer | ✅ si Windows 11 |
| CPU | Quad-core 2,5 GHz minimum recommandé. Epic cite 12–16 cœurs comme base pratique pour compiler en local | i7 13e gen H | ✅ (compilation C++ correcte, pas rapide) |
| RAM | 32 Go recommandés | 64 Go DDR5 6000 | ✅ largement |
| VRAM | 8 Go ou plus | RTX 2000 Ada, 8 Go | ✅ juste à la limite |
| Lumen / MegaLights | DX12, SM6 activé, NVIDIA « RTX-2000 series or newer » | Génération Ada (plus récente) | ✅ |
| Nanite / Virtual Shadow Maps | DX12 avec SM 6.6 atomics, SM6 activé | Ada | ✅ |

**Point de vigilance** : c'est un GPU **mobile** dans un châssis 14 pouces, avec une puissance limitée. La station de référence d'Epic a une RTX 4080 16 Go. Pour le simulateur, il faudra donc viser 1080p, une qualité Medium/High, le TSR, et des scènes raisonnables. En FPV, la fluidité (≥ 90–120 i/s) compte plus que l'effet « waouh ».

---

## 2. Matrice de compatibilité vérifiée

| Composant | Version / fait vérifié | Compatible UE 5.8 ? | Source |
|---|---|---|---|
| **Visual Studio** (côté Epic) | 5.8 : VS 2022 **17.14+** ou VS 2026 **18.0+** ; « Use Visual Studio 2026 for general development » ; VS 2019 non supporté | — | Epic, *Setting Up Visual Studio* |
| **MSVC** | min **14.44.35211**, recommandé 14.50.35723, **14.51 non supporté** | — | idem |
| **Windows SDK** | min 10.0.22621.0, recommandé 10.0.26100 | — | idem |
| **.NET** | .NET 10.0 pour VS 2026 | — | idem |
| **Workloads VS** | .NET desktop, Desktop C++, .NET MAUI, Game development with C++ (+ profiling tools, ASan, SDK, Unreal Engine installer) | — | idem |
| **Project AirSim** (IAMAI, MIT) | UE **5.2 (LTS), 5.7 ou 5.8** ; Windows 11 + VS 2022 C++ build tools ; `build.cmd` choisit **MSVC 14.44** pour UE 5.7/5.8 ; Python > 3.10 | ✅ officiellement | Doc Project AirSim (index, setup Windows) |
| **Cesium for Unreal** (Apache 2.0) | Support UE 5.8 ajouté en **v2.28.0 (2026-07-01)** ; depuis v2.29.0, UE **5.6+** requis ; dernière version **v2.31.0 (2026-11-02)** | ✅ | Changelog Cesium |
| **PX4** | Stable **v1.18** ; interface simulateur = MAVLink sur **TCP 4560** (`HIL_SENSOR`, `HIL_GPS`, `HIL_ACTUATOR_CONTROLS`…), lockstep | indépendant du moteur | Doc PX4 *Simulation* |
| **ArduPilot SITL** | **Interface JSON** sur UDP (`--model json:127.0.0.1`), mode `no_lockstep` pour un simulateur temps réel ; Project AirSim listé parmi les simulateurs | indépendant du moteur | Doc ArduPilot *JSON interface*, *Simulation* |
| **Unreal MCP** (Epic) | Plugin **expérimental** livré avec 5.8, serveur MCP dans l'éditeur : `http://127.0.0.1:8000/mcp` | ✅ (à partir de 5.8) | Notes de version 5.8 + page *Unreal MCP* |
| **Plugin Claude Code d'Epic** | `unreal-engine-skills-for-claude-code`, **v3.1.1 (1er oct. 2026)**, « Verified », 3 skills + 1 hook | ✅ | Fiche officielle claude.com/plugins |
| **Claude Code** | Windows 10 1809+ ; Git for Windows optionnel (pour l'outil Bash) ; **connexion internet requise** ; abonnement Pro/Max/Team/Enterprise ou Console | — | Doc Claude Code *Setup* |

**Conséquences pratiques :**
1. **Reste sur UE 5.8.** La doc Epic est déjà passée en 5.9 par défaut, mais Project AirSim ne liste que 5.2/5.7/5.8. Le changelog Cesium mentionne 5.8 et rien sur 5.9.
2. **Une seule chaîne de compilation qui convient à tout** : **VS 2022 17.14 + MSVC 14.44** (≥ 14.44.35211). Elle est dans le tableau Epic pour 5.8, et c'est celle que Project AirSim sélectionne. Si tu n'utilises jamais Project AirSim, VS 2026 (le choix recommandé par Epic) convient aussi. Évite **MSVC 14.51** dans tous les cas.
3. **Le simulateur peut être 100 % offline, mais pas les outils Claude.** Claude Code a besoin d'internet pendant le **développement**. Le jeu packagé, lui, tourne sans réseau.

---

## 3. Ce que la documentation dit d'important pour ton projet

### 3.1 Project AirSim : utile, mais pas pensé pour le pilotage FPV
- ✅ Types de drones supportés (FAQ officielle) : **quadrotor, hexarotor, VTOL tailsitter quad-x, VTOL tiltrotor**. En plus, des **avions** via JSBSim (exemples Cessna 310, Skywalker X8).
- ✅ Le drone se choisit dans des **fichiers de configuration JSONC** (`airframe-setup` : `quadrotor-x`, `hexarotor-x`, `vtol-quad-x-tailsitter`, `vtol-quad-tiltrotor`), et non dans un menu en jeu.
- ✅ Contrôleurs : Simple Flight (les 4 types), PX4 (les 4 en SITL, seulement le quad en HITL), ArduPilot (quad et hexa en SITL), Manual Controller.
- ✅ **Pilotage manuel** : par une manette Xbox, via un **script Python client** (`xbox_rc.py`) qui envoie les voies RC au simulateur. Simple Flight accepte un mode angle ou un mode rate.
- ✅ La physique « Fast Physics » est **simplifiée** : corps cuboïde, rotors en masses ponctuelles, traînée des faces, actionneur du premier ordre (`smoothing-tc`).
- ✅ La batterie est un **outil d'estimation** (décharge simple ou modèle de consommation des moteurs), pas une simulation de tension sous charge.
- ✅ Les binaires publiés peuvent être en retard sur la branche principale. Pour UE 5.8, il faut **compiler depuis les sources**.

➡️ **Lecture** : excellent pour l'autonomie, les capteurs, les missions et les VTOL. Pour le « ressenti FPV réel » choisi dans un menu, ses limites (physique simple, manette via Python, choix par JSON) imposeraient d'écrire beaucoup de code autour.

### 3.2 Entrées : un piège trouvé dans les notes de version 5.8
- ✅ « *Deprecate the Raw Input plugin in favor of the newer Game Input experimental plugin* » : **Raw Input**, l'ancienne voie pour les joysticks HID génériques, est **déprécié**.
- Or une **radiocommande USB** (EdgeTX/OpenTX) se présente comme un joystick HID générique, pas comme une manette Xbox.
- ⚠️ Il faudra donc **valider tôt** que le plugin expérimental *Game Input for Windows* lit bien ta radio. Plan B : une petite bibliothèque d'entrée tierce (ex. SDL) intégrée en C++.

### 3.3 Cartes et terrains offline avec Cesium
- ✅ Les données **Cesium ion** (World Terrain, Bing, OSM Buildings) **demandent internet**. Une version on-premise existe, sous **licence commerciale**.
- ✅ Tes propres données (3D Tiles, imagerie TMS) peuvent être **chargées directement depuis le disque**.
- ✅ Les Photorealistic 3D Tiles de Google imposent l'affichage des crédits Google (conditions Google Maps). C'est un service en ligne, donc à exclure.
- ⚠️ La FAQ Cesium affiche une liste de versions d'Unreal **périmée** (4.26–5.0). C'est le **changelog** qui fait foi (UE 5.6+, 5.8 inclus).
- ➡️ Inventaire complet des terrains importables hors ligne (Fab, Copernicus, photogrammétrie, Gaea) : voir `terrains-offline.md`.

### 3.4 Unreal MCP + Claude Code (fonctionnement officiel)
- ✅ Le serveur tourne **dans l'éditeur**, en local uniquement, **sans authentification**. Il est expérimental : les API peuvent changer.
- ✅ Les outils viennent du **Toolset Registry** (plugin *All Toolsets*) : acteurs, Blueprints, matériaux, Sequencer, widgets UMG, tests d'automatisation…
- ✅ Par défaut, l'agent ne voit que 3 méta-outils (`list_toolsets`, `describe_toolset`, `call_tool`) et découvre le reste à la demande.
- ✅ On peut **écrire ses propres outils** en Python (`Content/Python/`, classe `unreal.ToolsetDefinition`, décorateur `@toolset_registry.tool_call`) ou en C++ (`UToolsetDefinition`, `UFUNCTION(meta=(AICallable))`).
- ✅ Les appels sont exécutés **un par un** sur le game thread. Ajouter un nouvel `UFUNCTION` demande de **redémarrer l'éditeur**.
- ✅ Il existe une variable `ModelContextProtocol.EnableAnalytics` (activée par défaut) qui « *gate telemetry emission* ». Pour l'esprit offline, mets-la à `false`.
- ✅ Le plugin Claude d'Epic contient les skills `create-toolset`, `unreal-mcp`, `unreal-skill` et un hook `SessionStart` qui détecte les projets Unreal. La fiche avertit qu'il « *can run code without asking* » : il a un accès large et en direct à l'éditeur.

---

## 4. Propositions

### Proposition A : Project AirSim (UE 5.8) tel quel, plus un menu de sélection
- On compile Project AirSim pour 5.8 et on ajoute un menu UMG qui charge la config JSONC du drone choisi.
- **+** Quatre types multirotors/VTOL et des avions disponibles tout de suite ; PX4/ArduPilot ; nombreux capteurs ; licence MIT.
- **−** Physique simplifiée, pilotage manuel via un script Python, architecture « client/serveur » orientée recherche. On se bat contre l'outil pour obtenir un ressenti FPV.
- **Pour qui** : si la priorité est l'**autonomie, les missions et les VTOL**, pas les sensations de pilotage.

### Proposition B : simulateur Unreal natif avec ton propre modèle de vol
- Un plugin C++ `DroneSim` dans ton projet UE 5.8 : physique maison à pas fixe, contrôleur de vol maison, catalogue de drones en **Data Assets**, menu de sélection en jeu.
- **+** Ressenti maîtrisé, menu natif, latence minimale, 100 % offline, et Claude peut t'aider via MCP dès le premier jour.
- **−** Il faut écrire la physique et le contrôleur. Pas de PX4/ArduPilot au départ.
- **Pour qui** : si la priorité est de **piloter** différents drones de façon réaliste.

### ⭐ Proposition C (recommandée) : B d'abord, puis passerelles SITL
- **Étape 1** : la proposition B, pour les drones pilotés à la main (FPV, cinewhoop, drone photo).
- **Étape 2** : ajout d'un « contrôleur externe » branché sur **ArduPilot SITL (interface JSON, UDP local)** et/ou **PX4 SITL (MAVLink TCP 4560)**. Ça donne les modes GPS, les missions et les **VTOL** sans écrire leur autopilote.
- **Étape 3, optionnelle** : réutiliser Project AirSim pour des scénarios de recherche (capteurs LiDAR/radar, multi-drones).
- **Pourquoi** : c'est la seule option qui coche à la fois « **réel** au pilotage », « **choix du drone dans le simulateur** » et « **offline** », et qui reste extensible.

---

## 5. Catalogue de drones proposé (choisi dans le menu)

| # | Type | Contrôle | Modes | Moteur de vol | Étape |
|---|---|---|---|---|---|
| 1 | **FPV 5" freestyle/racing** | radio ou manette | Acro, Angle | modèle maison | 1 |
| 2 | **Cinewhoop 3" (hélices carénées)** | radio ou manette | Acro, Angle | modèle maison (+ effet des carénages) | 1 |
| 3 | **Drone photo GPS** (type grand public) | manette | Angle, maintien d'altitude, maintien de position, retour au départ | modèle maison (+ estimateur) | 1–2 |
| 4 | **Hexacoptère de charge** | manette | Angle, Position | modèle maison | 2 |
| 5 | **VTOL** (tailsitter / tiltrotor) | manette + autopilote | Transition, missions | ArduPilot ou PX4 SITL | 2–3 |
| 6 | **Aile volante / avion** | manette + autopilote | Manuel, stabilisé, missions | ArduPilot SITL (ou JSBSim via Project AirSim) | 3 |

Chaque type est un fichier `DA_Drone_<Nom>` (Primary Data Asset). On ajoute un drone **sans toucher au code**.

---

## 6. Architecture dans Unreal 5.8 (proposition C)

```
Plugin DroneSim (C++, Runtime)
├── UDroneDefinition : UPrimaryDataAsset      ← un par type de drone
│     mesh, géométrie moteurs, masse/inertie, moteurs/hélices, batterie,
│     caméra FPV (angle, FOV), type de contrôleur, modes autorisés
├── ADronePawn : APawn
│   ├── UDroneFlightModelComponent   physique 6DDL, pas fixe 1–2 kHz, unités SI
│   ├── UFlightControllerComponent   interface :
│   │     ├── FInternalFC   (PID rate / angle / position)
│   │     ├── FArduPilotJsonBridge  (UDP local)          ← étape 2
│   │     └── FPx4MavlinkBridge     (TCP 4560)          ← étape 2
│   ├── UDroneSensorsComponent       IMU/baro/GPS bruités
│   └── UFpvCameraComponent          caméra inclinée + post-process fisheye
├── UDroneCatalogSubsystem           liste les UDroneDefinition (Asset Manager)
└── Entrées : Enhanced Input (manettes) + Game Input for Windows (radio, à valider)

UI (UMG) : WBP_MainMenu → WBP_DroneSelect (vignette, caractéristiques) → WBP_MapSelect → vol
Monde    : Landscape importé (heightmap) ou Cesium for Unreal avec tuiles LOCALES uniquement
Données  : Saved/FlightLogs/*.csv (log + replay)
```

**Pièges connus à traiter dès le départ :**
- **Unités** : Unreal travaille en **centimètres**, la physique en mètres (SI). Il faut une seule couche de conversion, et la physique reste en SI.
- **Pas fixe** : la physique ne doit pas dépendre de la fréquence d'images (accumulateur de temps, plus interpolation à l'affichage).
- **Le cœur physique reste du C++ « pur »**, sans dépendance à Unreal. On peut ainsi le **tester hors de l'éditeur**, y compris dans une session cloud Claude Code sous Linux.

---

## 7. Mise en place de Claude pour développer (procédure officielle)

> À faire **sur ton PC** : la session cloud actuelle ne peut pas lancer Unreal.

1. **Installer Claude Code sous Windows** (doc *Setup*) : PowerShell `irm https://claude.ai/install.ps1 | iex` ou `winget install Anthropic.ClaudeCode`. Installe aussi **Git for Windows** (recommandé : l'outil Bash en a besoin).
2. **Dans Unreal 5.8** (doc *Unreal MCP*) :
   - *Edit → Plugins* : activer **Unreal MCP** et **All Toolsets** (le Toolset Registry s'active tout seul), puis redémarrer l'éditeur.
   - *Edit → Editor Preferences → General → Model Context Protocol* : cocher **Auto Start Server** (`http://127.0.0.1:8000/mcp`).
   - Console de l'éditeur : `ModelContextProtocol.GenerateClientConfig ClaudeCode`. Ça écrit `.mcp.json` à la racine du projet :
     ```json
     { "mcpServers": { "unreal-mcp": { "type": "http", "url": "http://127.0.0.1:8000/mcp" } } }
     ```
   - (Offline) Console : `ModelContextProtocol.EnableAnalytics 0`.
3. **Installer le plugin Claude d'Epic** (fiche officielle) :
   ```
   claude plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
   ```
4. **Lancer `claude` depuis la racine du projet Unreal**, l'éditeur déjà ouvert. Test : « *What actors do I have selected?* ».
   Optionnel : le plugin **Terminal** d'Unreal permet de garder Claude dans l'éditeur (`set TERM=xterm-256color`, puis `cd /d "<projet>"`, puis `claude`).
5. **Outils propres au projet** (proposé) : un toolset Python `DroneSimToolset` (`Plugins/DroneSim/Content/Python/`) avec `list_drone_types`, `spawn_drone(type, lieu)`, `set_wind(vitesse, rafales)`, `run_hover_test(type)`, `export_last_flight_log()`. Le skill `create-toolset` du plugin Epic génère le squelette. Claude pourra alors **tester lui-même** les drones dans l'éditeur.
6. **Skills du projet** (proposé) : `.claude/skills/drone-sim/SKILL.md`, qui décrit les conventions (SI vs cm, pas fixe, structure des Data Assets) pour que Claude les respecte partout.
7. **Git** : le projet Unreal contient de gros binaires (`.uasset`, `.umap`). Il faut **Git LFS**, plus un `.gitignore` Unreal (Binaries/, Intermediate/, Saved/, DerivedDataCache/).

---

## 8. Plan de démarrage proposé

| Étape | Contenu | Où |
|---|---|---|
| 0 | Vérifier Windows 11, installer VS 2022 17.14 (MSVC 14.44) **ou** VS 2026, Git + LFS, Claude Code ; activer Unreal MCP | ton PC |
| 1 | Cœur physique C++ pur + tests (vol stationnaire, réponse aux échelons) | cloud ou PC |
| 2 | Projet UE 5.8 « DroneSim » : plugin, Data Asset, pawn, caméra FPV, manette, **menu de sélection avec 2 drones** (FPV 5" + drone photo) | ton PC + Claude/MCP |
| 3 | Test de la radio USB avec *Game Input for Windows* (sinon plan B) | ton PC |
| 4 | Réalisme (moteurs, batterie, vent, effet de sol), terrain local | PC |
| 5 | Passerelle ArduPilot JSON / PX4 → VTOL et missions | PC |

---

## 9. Points ouverts

1. Windows 11 ? (recommandé par Epic et requis par Project AirSim)
2. As-tu une **radiocommande USB** (EdgeTX/OpenTX), ou seulement une manette ?
3. Proposition **C** validée ? Avec quels drones pour la première version (je propose le FPV 5" et le drone photo GPS) ?
4. Le dépôt `info1` doit-il contenir le projet Unreal (avec Git LFS), ou seulement le cœur physique et la doc ?

---

## Sources officielles lues (18/12/2026)

- Epic – Notes de version UE 5.8 (MCP Server expérimental, dépréciation de Raw Input) : https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes
- Epic – Unreal MCP dans l'éditeur : https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?application_version=5.8
- Epic – Hardware and Software Specifications (5.8) : https://dev.epicgames.com/documentation/en-us/unreal-engine/hardware-and-software-specifications-for-unreal-engine?application_version=5.8
- Epic – Setting Up Visual Studio (tableau des versions) : https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine
- Anthropic – Plugin « Unreal Engine Skills » : https://claude.com/plugins/unreal-engine-skills-for-claude-code
- Claude Code – MCP : https://code.claude.com/docs/en/mcp · Plugins : https://code.claude.com/docs/en/plugins · Skills : https://code.claude.com/docs/en/skills · Setup : https://code.claude.com/docs/en/setup
- Project AirSim – Accueil : https://iamaisim.github.io/ProjectAirSim/index.html · Setup Windows : https://iamaisim.github.io/ProjectAirSim/development/dev_setup_win.html · Contrôleurs : https://iamaisim.github.io/ProjectAirSim/controllers/controllers.html · Simple Flight : https://iamaisim.github.io/ProjectAirSim/controllers/simple_flight.html · Config robot : https://iamaisim.github.io/ProjectAirSim/config_robot.html · Fast Physics : https://iamaisim.github.io/ProjectAirSim/physics/fast-physics.html · FAQ : https://iamaisim.github.io/ProjectAirSim/faq.html · Batterie : https://iamaisim.github.io/ProjectAirSim/sensors/battery.html
- PX4 – Simulation : https://docs.px4.io/main/en/simulation/index.html · Simulateurs communautaires : https://docs.px4.io/main/en/simulation/community_supported_simulators.html
- ArduPilot – Interface JSON : https://ardupilot.org/dev/docs/sitl-with-JSON.html · Simulation : https://ardupilot.org/dev/docs/simulation-2.html
- Cesium for Unreal – Changelog : https://cesium.com/learn/cesium-unreal/ref-doc/changes.html · FAQ : https://cesium.com/learn/unreal/unreal-faq/
