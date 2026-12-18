# Simulateur de drone réaliste 100 % offline — étude de faisabilité et besoins

> Document d'exploration (méthode *system design* : exigences → architecture → approfondissement → performance/fiabilité → compromis).
> Date : 18 décembre 2026. Statut : **proposition à valider**.
> **Mise à jour :** tu disposes d'Unreal Engine 5.8. Le choix du moteur et les compatibilités vérifiées sont dans [`propositions-unreal-5.8.md`](propositions-unreal-5.8.md), qui remplace la recommandation Godot ci-dessous. Le modèle physique (§3) reste valable.

---

## 0. En bref

**C'est faisable**, même seul ou à deux, à condition de :

1. **Choisir quel « réel » on vise.** Un simulateur FPV (pilotage manuel, sensations), un simulateur de drone GPS grand public (stabilisé, missions) et un simulateur de recherche (autonomie, capteurs) sont trois produits différents.
2. **Séparer le cœur physique du moteur 3D.** C'est la décision d'architecture qui compte le plus. Le réalisme vient du modèle de vol, du contrôleur et des latences, pas des graphismes.
3. **Préparer les données (terrain, cartes) une fois, puis les embarquer.** « Offline » veut dire aucun appel réseau à l'exécution. Ça exclut les API de cartes en ligne (Google, Mapbox, Bing), dont les conditions d'utilisation interdisent en général la mise en cache hors ligne.

**Recommandation par défaut** : un noyau de dynamique de vol en **C++** (bibliothèque autonome, testable sans affichage), affiché dans **Godot 4** (open source, licence MIT, léger, aucun compte ni serveur de licence). Le **PX4 ou ArduPilot SITL** se branche plus tard par MAVLink/JSON si on veut le mode GPS/autonome.

---

## 1. Exigences

### 1.1 Trois profils possibles (à trancher en premier)

| Profil | Ce que « réel » veut dire | Contrôleur de vol | Exemple de référence (pour comparer les sensations, pas pour copier) |
|---|---|---|---|
| **A. FPV / acro** | Inertie, réponse des moteurs, *prop wash*, rates, latence vidéo, crash | Boucle de vitesse angulaire (style Betaflight) | Simulateurs FPV du commerce |
| **B. Drone « photo » GPS** | Stabilisation, maintien de position, dérive due au vent, batterie, retour au départ | Mode angle et position, estimateur d'état | Drones grand public |
| **C. Recherche / autonomie** | Capteurs bruités, vrai firmware, scripts, missions, vision | PX4 / ArduPilot en SITL | Gazebo + PX4 |

➡️ **Hypothèse retenue dans ce document : A en premier, puis B.** L'architecture permet d'ajouter C sans tout réécrire.

### 1.2 Exigences fonctionnelles

- Piloter un quadricoptère en temps réel avec une manette **ou une vraie radiocommande USB** (EdgeTX/OpenTX en mode joystick).
- Modes de vol : **Acro** (rate), **Angle/Horizon**, puis **Position/GPS** et **missions**.
- Vues : FPV (caméra inclinée, grand angle), troisième personne, vue depuis le sol (LOS).
- Plusieurs drones configurables par fichier (masse, inertie, moteurs, hélices, batterie).
- Environnements : terrain plat d'entraînement, terrain réel reconstruit (relief et photo aérienne), obstacles et portes.
- Vent, rafales, turbulence ; collisions et crash ; batterie qui se vide.
- **Enregistrement et replay** des vols, logs façon *blackbox* exportables (CSV).
- (Profil B/C) Liaison avec une station sol (QGroundControl) en local.

### 1.3 Exigences non fonctionnelles

| Exigence | Cible |
|---|---|
| **Offline** | 0 requête réseau à l'exécution, installation possible depuis une clé USB, aucun compte ni serveur de licence |
| Fréquence de la physique | **1 kHz minimum** (2 kHz confortable), pas de temps fixe |
| Fréquence d'affichage | 60 i/s minimum, **120–144 i/s** souhaité en FPV |
| Latence entrée → image | < 40 ms (ordre de grandeur d'une vraie liaison FPV) |
| Déterminisme | Même entrée + même graine → même vol (pour le replay et les tests) |
| Matériel visé | PC portable de milieu de gamme (GPU intégré récent ou GTX 1060 / RX 580 et plus) |
| OS | Windows et Linux (macOS en option) |

### 1.4 Contraintes

- Équipe réduite (1–3 personnes), budget ≈ 0 € → logiciels libres ou gratuits.
- Projet d'apprentissage : le code doit rester lisible et testable.
- Licences des données géographiques à respecter (voir §3.6).

---

## 2. Architecture générale

```
                  ┌────────────────────────────────────────────────────────────┐
                  │                    APPLICATION (Godot 4)                   │
                  │                                                            │
 Manette / Radio ─┼─► [Entrées] ──► consignes RC (thr, roll, pitch, yaw, aux)  │
   USB (HID)      │                       │                                    │
                  │                       ▼                                    │
                  │   ┌──────────────────────────────────────┐                 │
                  │   │  CONTRÔLEUR DE VOL (choix)           │                 │
                  │   │  • interne : PID rate/angle/position │◄──── capteurs   │
                  │   │  • externe : PX4/ArduPilot SITL ─────┼──► MAVLink/JSON │
                  │   └──────────────┬───────────────────────┘     (localhost) │
                  │                  │ commandes moteurs (0..1)                │
                  │                  ▼                                         │
                  │   ┌──────────────────────────────────────┐                 │
                  │   │  NOYAU PHYSIQUE (lib C++, 1–2 kHz)   │                 │
                  │   │  corps rigide 6DDL · moteurs · hélices│                │
                  │   │  aéro · effet de sol · batterie · vent│                │
                  │   │  → état vrai (pos, vit, att, ω, …)    │                │
                  │   └───────┬──────────────────┬───────────┘                 │
                  │           │ état vrai        │ requêtes de collision       │
                  │           ▼                  ▼                             │
                  │   [Capteurs simulés]   [Monde : terrain, obstacles]        │
                  │   IMU, baro, mag, GPS  (collisions du moteur 3D, ex. Jolt) │
                  │           │                                                │
                  │           ▼                                                │
                  │   [Rendu 3D] caméra FPV (fisheye), OSD, vues, effets       │
                  │   [Enregistreur] logs blackbox, replay déterministe        │
                  └────────────────────────────────────────────────────────────┘
                                   │ fichiers locaux uniquement
                                   ▼
          assets/ (terrains, modèles glTF)   config/ (drones .toml)   logs/
```

### 2.1 Flux de données sur une itération

1. Lecture des entrées à ≥ 250 Hz (manette, radio).
2. Le contrôleur de vol calcule les commandes moteurs à partir des consignes et des **capteurs simulés** (jamais de l'état vrai, sinon le vol est trop parfait).
3. Le noyau physique avance de N pas fixes (ex. 1 ms) pour rattraper le temps réel.
4. Le rendu **interpole** entre les deux derniers états physiques (affichage fluide, physique indépendante de la fréquence d'images).
5. L'enregistreur écrit entrées, état et commandes moteurs (pour le replay et l'analyse).

### 2.2 Interfaces clés

| Interface | Forme | Pourquoi |
|---|---|---|
| Noyau physique ↔ application | API C (`sim_create`, `sim_step(dt, motor_cmds)`, `sim_get_state`) + liaison GDExtension | Le noyau reste testable sans Godot et réutilisable avec un autre moteur |
| Contrôleur interne ↔ noyau | Appel direct en mémoire | Latence nulle, déterministe |
| PX4 SITL ↔ simulateur | MAVLink sur TCP local (messages `HIL_SENSOR`, `HIL_GPS`, `HIL_ACTUATOR_CONTROLS`) | Interface standard de PX4 pour les simulateurs externes |
| ArduPilot SITL ↔ simulateur | Interface JSON (UDP local) de l'ArduPilot SITL | Permet de garder **notre** physique avec **leur** firmware |
| Station sol | QGroundControl ↔ SITL en localhost | Fonctionne sans internet |

---

## 3. Approfondissement

### 3.1 Modèle physique (là où se joue le réalisme)

**État** : position `p` (repère monde), vitesse `v`, orientation `q` (quaternion), vitesse angulaire `ω` (repère drone), vitesse de rotation de chaque moteur `Ω_i`, état de la batterie.

**Forces**
- Gravité : `m·g`.
- Poussée de chaque hélice : `T_i = k_T · Ω_i²`, corrigée par la vitesse axiale de l'air (une hélice pousse moins quand le drone monte vite).
- **Traînée des rotors** (« H-force ») : `F = −k_D · (ΣΩ_i) · v_⊥`. Ce terme, linéaire en vitesse, est souvent oublié ; c'est lui qui donne la sensation de « glisse » réaliste en virage.
- Traînée du corps : `½·ρ·C_d·A·|v|·v`.
- **Effet de sol** (Cheeseman–Bennett) : `T_sol = T / (1 − (R / 4z)²)`, valable pour z > R/4 environ.
- Vent : vent moyen, rafales et turbulence de type **Dryden** (filtres sur un bruit blanc).

**Couples**
- Roulis et tangage : différence de poussée × bras de levier (géométrie en X).
- Lacet : `Σ ±k_Q·Ω_i²` **plus la réaction d'inertie des rotors** `J_r·dΩ_i/dt`. Sans ce terme, le lacet manque de « punch ».
- Équation d'Euler : `I·ω̇ = τ − ω × (I·ω)` (+ effets gyroscopiques des rotors).

**Moteurs et ESC**
- Premier ordre : `dΩ/dt = (Ω_cmd − Ω) / τ_m`, avec τ_m ≈ 20–50 ms selon la taille.
- `Ω_max ≈ KV · V_batterie_sous_charge · η` : le drone devient mou quand la batterie faiblit, comme en vrai.
- Optionnel : asymétrie montée/descente, courbe de poussée non linéaire mesurée.

**Batterie**
- Modèle de Thévenin : `V = OCV(SoC) − I·R_int − V_RC`, où le courant vient de la puissance des moteurs.
- Résultat attendu : chute de tension sous forte charge, puis fin de vol réaliste.

**Phénomènes avancés (phase 3+)**
- *Prop wash* / état d'anneau tourbillonnaire en descente verticale : perte de poussée et vibrations quand la vitesse de descente approche la vitesse induite. Un modèle empirique suffit.
- Flexion des bras, vibrations transmises à l'IMU.

**Intégration numérique**
- Pas fixe de 1 ms (ou 0,5 ms), **RK4** ou Euler semi-implicite, renormalisation du quaternion à chaque pas.
- Coût : quelques microsecondes par pas pour un drone. Le CPU n'est pas le problème.

**Exemple de fichier drone (`config/drones/quad5.toml`)**

```toml
[frame]
name          = "Quad 5 pouces 6S"
mass_kg       = 0.65          # avec batterie
arm_length_m  = 0.11
inertia_kgm2  = [0.0021, 0.0021, 0.0038]   # Ixx, Iyy, Izz
drag_cd_area  = [0.008, 0.008, 0.012]      # Cd·A par axe (m²)

[motor]
kv            = 1950
tau_s         = 0.030
rotor_inertia = 2.0e-6        # kg·m²

[prop]
diameter_m    = 0.127
k_thrust      = 1.9e-6        # N/(rad/s)²  -> à calibrer
k_torque      = 2.6e-8        # N·m/(rad/s)²
k_rotor_drag  = 1.0e-5

[battery]
cells         = 6
capacity_mah  = 1300
r_internal    = 0.012         # ohm par cellule

[camera]
tilt_deg      = 30
fov_deg       = 140
```

> Les valeurs ci-dessus sont des **ordres de grandeur à calibrer**, pas des données mesurées.

### 3.2 Contrôleur de vol

| Option | Avantages | Inconvénients | Quand |
|---|---|---|---|
| **Interne** (notre code) | Simple, déterministe, pédagogique, aucune dépendance | Il faut écrire les PID, les rates, le mixer, l'airmode | **MVP, profil A** |
| **PX4 SITL** | Vrai firmware, modes GPS, missions, QGroundControl | Linux/WSL conseillé, plus lourd à intégrer | Profil B/C |
| **ArduPilot SITL (JSON)** | Vrai firmware, interface très simple pour une physique externe | Même remarque | Profil B/C |
| **Betaflight SITL** | Le vrai firmware FPV | Support SITL limité et peu maintenu côté Gazebo ; il existe des projets communautaires (ex. SimITL) | À tester en phase 4, pas avant |

Pour le contrôleur interne (profil A) :
- Boucle de vitesse angulaire : PID + *feedforward*, filtre sur le terme D, **airmode**.
- Courbes de rates « façon Betaflight » (sensibilité au centre, vitesse max, expo) dans le fichier de config.
- Mixer quad X → 4 commandes moteurs, avec gestion de la saturation.
- Ensuite : mode Angle (boucle d'attitude au-dessus de la boucle rate), puis Position (estimateur, voir §3.3).

### 3.3 Capteurs simulés

| Capteur | Fréquence | Modèle d'erreur minimal |
|---|---|---|
| Gyroscope | 1–8 kHz | bruit blanc + biais qui dérive lentement (marche aléatoire) + vibrations moteurs |
| Accéléromètre | 1 kHz | idem + saturation (±16 g) |
| Baromètre | 50–100 Hz | bruit ~0,1–0,5 m + perturbation par effet de sol/prop wash |
| Magnétomètre | 50–100 Hz | bruit + perturbation par le courant moteurs |
| GPS | 5–10 Hz | latence 100–200 ms, erreur horizontale 1,5–3 m qui varie lentement, pertes de fix |
| Télémètre / flux optique | 50–100 Hz | portée max, bruit, perte sur surface uniforme |
| Caméra FPV | fréquence d'affichage | FOV, inclinaison, latence, effet « analogique » optionnel |

Les paramètres de bruit d'un vrai capteur peuvent se tirer de sa fiche technique (densité de bruit, instabilité de biais).

Pour le profil B, il faut un **estimateur d'état** (filtre complémentaire au début, EKF ensuite) qui lit ces capteurs. On peut aussi déléguer à PX4/ArduPilot, qui ont le leur.

### 3.4 Rendu et caméra FPV

- **Grand angle** : un FOV de 120–150° en projection rectiligne donne une image très déformée. Les solutions habituelles : rendu dans un *cubemap* puis shader **fisheye**, ou distorsion en barillet en post-traitement.
- Caméra inclinée de 20–45° (paramètre du drone), OSD (tension, temps, RSSI simulé).
- Effets optionnels : bruit et neige de la vidéo analogique, flou de mouvement léger, *rolling shutter*.
- Vue troisième personne et vue « pilote au sol » pour l'apprentissage.

### 3.5 Entrées

- Godot gère nativement manettes et joysticks. Une radio EdgeTX branchée en USB apparaît comme un joystick HID.
- Écran de **calibration** : min/centre/max par axe, inversion, attribution des voies, zone morte, mode 1/2.
- Lecture aussi rapide que possible (≥ 250 Hz) et horodatée, pour ne pas ajouter de latence.

### 3.6 Monde et terrains hors ligne

**Principe** : une chaîne de préparation qui tourne **une fois** (éventuellement avec internet), dont la sortie est embarquée dans le jeu. À l'exécution, tout est lu sur le disque.

```
 Données ouvertes            Préparation (outils libres)            Embarqué dans le jeu
 ─────────────────           ───────────────────────────            ────────────────────
 MNT (relief)     ─┐
 Ortho-photo      ─┼──► GDAL / QGIS : reprojection, découpe, ──►  assets/terrains/<zone>/
 OSM (bâtiments)  ─┤     carte de hauteur 16 bits, tuiles           heightmap.exr / .r16
 Nuages LiDAR     ─┘     Blender (+ BlenderGIS) : bâtiments,        albedo_*.ktx2
                         arbres, export glTF                        buildings.glb
                                                                    zone.toml (origine, licence)
```

**Sources de données possibles** (à vérifier selon le pays et la zone) :
- Monde entier : **Copernicus DEM GLO-30** (relief, résolution 30 m), **Sentinel-2** (images à 10 m), **OpenStreetMap** (bâtiments, routes ; licence ODbL, attribution obligatoire).
- France : **IGN** (RGE ALTI 1 m, BD ORTHO 20 cm, LiDAR HD), ouvert sous Licence Ouverte Etalab.
- Autres pays : beaucoup d'agences cartographiques nationales publient des données ouvertes (ex. swisstopo).
- **Photogrammétrie de ses propres terrains** : photos prises avec un vrai drone → OpenDroneMap ou Meshroom → maillage texturé. C'est le plus réaliste pour un spot connu.

**À éviter** : Google Photorealistic 3D Tiles, Mapbox, Bing, etc. Ce sont des services en ligne, et leurs conditions interdisent en général le pré-téléchargement pour un usage hors ligne.

**Ordre de grandeur de stockage** : une zone de 2 × 2 km avec une ortho à 20 cm fait 10 000 × 10 000 px, soit environ 300 Mo bruts, et 50–100 Mo compressés. Un relief à 1 m fait 4 M d'échantillons, ce qui est trivial. Il faut un **LOD** (niveaux de détail) pour le terrain ; dans Godot, l'extension open source *Terrain3D* le gère.

### 3.7 Données, logs et replay

- `config/drones/*.toml`, `config/rates/*.toml`, `config/scenarios/*.toml` : texte lisible et versionnable.
- Log de vol : en-tête (version, drone, graine aléatoire), puis lignes horodatées (entrées, commandes moteurs, gyro, attitude, position, tension). Exporté en **CSV** pour l'analyser dans un tableur ou en Python.
- **Replay déterministe** : on ré-injecte les entrées enregistrées avec la même graine. C'est beaucoup plus léger que d'enregistrer chaque image, mais ça impose un pas fixe et aucun appel à l'horloge système dans le noyau.

### 3.8 Gestion des erreurs

- Radio débranchée en vol → *failsafe* configurable (coupure ou atterrissage), comme sur un vrai drone.
- Divergence numérique (NaN, vitesse absurde) → détection, crash propre, sauvegarde du log.
- Perte de la liaison SITL → pause de la simulation, message clair, reconnexion.
- Asset de terrain absent ou corrompu → retour au terrain plat par défaut, jamais de téléchargement automatique.

---

## 4. Performance et fiabilité

| Poste | Budget | Commentaire |
|---|---|---|
| Physique (1 drone, 1 kHz) | < 1 % d'un cœur | La simulation de plusieurs drones est possible |
| Physique sur son propre thread | à décider | Pas indispensable au début ; utile si l'affichage fait des à-coups |
| Rendu | 60–144 i/s | Le vrai coût : terrain, ombres, végétation |
| Latence totale | < 40 ms | Entrée lue juste avant le pas physique, VSync réglable, pas de file d'images |
| Mémoire | 1–3 Go | Selon la zone chargée |
| Taille d'installation | 0,3–2 Go | Godot exporté est léger ; ce sont les terrains qui pèsent |

**Fiabilité « offline »** (liste de contrôle) :
- [ ] Aucun appel réseau dans le code (vérifiable au lancement en coupant le réseau, et avec un test automatique).
- [ ] Dépendances figées et copiées dans le dépôt ou dans une archive, pour pouvoir **compiler** sans internet.
- [ ] Documentation et aide intégrées à l'application.
- [ ] Mises à jour distribuées par fichier (zip ou installeur).
- [ ] Crédits et licences des données affichés dans l'application (obligatoire pour OSM, IGN, etc.).

**Validation du réalisme** (le vrai défi) :
1. **Tests physiques automatiques** : en vol stationnaire, Σ poussée ≈ m·g ; sans traînée l'énergie se conserve ; la réponse à un échelon a la constante de temps attendue.
2. **Calibration par identification** : on enregistre un vrai vol (logs *blackbox* Betaflight : gyro, consignes, moteurs), on rejoue les mêmes consignes dans le simulateur, et on ajuste `k_T`, `τ_m`, `k_D`, l'inertie… jusqu'à ce que les courbes se superposent.
3. **Bancs de poussée** publiés par les fabricants de moteurs (poussée et courant en fonction des gaz) pour calibrer moteurs et hélices.
4. **Retours de vrais pilotes** sur les sensations (c'est subjectif, mais indispensable pour le profil A).

---

## 5. Choix du moteur 3D : compromis

| Critère | **Godot 4** | **Unreal Engine 5** | **Unity** | **Gazebo (Jetty)** | **Web (Three.js / WASM)** |
|---|---|---|---|---|---|
| Licence | MIT, libre | Gratuit, redevance au-delà d'1 M$ de revenus | Gratuit (Personal) avec conditions | Libre (Apache 2.0) | Libre |
| 100 % offline | ✅ total (éditeur et jeu) | ⚠️ le jeu exporté oui ; l'éditeur passe par le launcher Epic | ⚠️ l'éditeur demande une activation de licence | ✅ une fois installé | ✅ si servi en local |
| Photoréalisme | Bon | **Excellent** | Très bon | Faible | Moyen |
| Poids / PC requis | Léger | Très lourd (éditeur de plusieurs dizaines de Go, GPU costaud) | Moyen | Léger | Léger |
| Courbe d'apprentissage | Douce | Raide (C++/Blueprints) | Moyenne (C#) | Moyenne (ROS conseillé) | Douce |
| Écosystème drone | À construire | Project AirSim (open source, UE5) | Ancien (Flightmare) | **PX4/ArduPilot natif** | Faible |
| Idéal pour | **Profil A/B, projet perso/étudiant** | Profil A/C avec beaucoup de moyens | — | **Profil C** | Démo / prototype |

**Décision proposée** : **Godot 4 + noyau C++**.
- Pour : entièrement libre et offline, léger, rapide à prendre en main, et l'export du jeu ne demande rien.
- Contre : moins photoréaliste qu'Unreal. On l'accepte, car en FPV le réalisme perçu vient surtout de la physique et de la latence.
- Porte de sortie : comme le noyau est une bibliothèque séparée, passer à Unreal plus tard ne demanderait de refaire que le rendu.

**Alternative si le profil C devient prioritaire** : PX4 SITL + Gazebo Jetty (version LTS, supportée par PX4 sur Ubuntu 24.04). Ça marche hors ligne une fois installé, au prix des graphismes.

---

## 6. Feuille de route

| Phase | Contenu | Critère de fin | Durée indicative* |
|---|---|---|---|
| **0. Prototype physique** | Équations en Python (numpy + matplotlib), sans affichage | Vol stationnaire stable, réponses aux échelons tracées | 1–2 semaines |
| **1. MVP pilotable** | Noyau C++ + Godot, terrain plat, manette, mode Acro, caméra FPV | On peut voler 5 minutes sans bug, à 60 i/s et plus | 3–6 semaines |
| **2. Réalisme** | Moteurs, batterie, traînée rotor, effet de sol, vent, crash, radio USB, rates | Des pilotes jugent les sensations crédibles ; tests physiques au vert | 4–8 semaines |
| **3. Mondes** | Chaîne de préparation des terrains, 1 zone réelle, obstacles, portes, chrono | Zone réelle chargée hors ligne, ≥ 60 i/s sur le PC visé | 3–6 semaines |
| **4. GPS et autonomie** | Capteurs bruités, mode Angle puis Position, pont PX4/ArduPilot SITL, QGroundControl | Mission automatique exécutée en local | 4–8 semaines |
| **5. Finition** | Logs, replay, calibration sur un vrai vol, menus, installeur offline | Installation sur un PC sans réseau, de zéro à « en vol » | 2–4 semaines |

\* Pour une personne à temps partiel. Estimation grossière, à revoir après la phase 1.

---

## 7. Ce dont on a besoin

### 7.1 Compétences

- **Maths** : vecteurs, matrices, **quaternions**, changements de repère.
- **Physique** : mécanique du solide (Newton–Euler), notions d'aérodynamique des hélices.
- **Automatique** : PID, filtres passe-bas ; plus tard le filtre de Kalman.
- **Programmation** : C++ (noyau), GDScript ou C# (jeu), Python (prototype et analyse), Git.
- **3D** : Blender (modèle du drone, décors), notions de SIG (QGIS/GDAL) pour les terrains.
- Un **pilote de drone** dans l'équipe ou parmi les testeurs : précieux pour juger le réalisme.

### 7.2 Logiciels (tous gratuits)

| Rôle | Outil |
|---|---|
| Moteur 3D | Godot 4.x |
| Noyau | Compilateur C++ (GCC/Clang/MSVC), CMake, godot-cpp (GDExtension) |
| Tests | Catch2 ou GoogleTest (C++), pytest (prototype) |
| Prototype et analyse | Python, numpy, matplotlib (ou un tableur pour les CSV) |
| 3D | Blender (+ BlenderGIS) |
| Terrains | QGIS, GDAL |
| Firmware (phase 4) | PX4 ou ArduPilot SITL, QGroundControl |
| Analyse de vrais vols | Betaflight Blackbox Explorer |

### 7.3 Matériel

- PC de développement : CPU 4 cœurs ou plus, 16 Go de RAM, GPU dédié conseillé (GTX 1060 / RX 580 ou mieux pour Godot ; RTX 3060 ou mieux si Unreal).
- Une manette (n'importe laquelle) pour commencer.
- **Optionnel mais très utile** : une radiocommande USB EdgeTX (environ 50–150 €) ; un vrai drone pour enregistrer des logs de calibration.

### 7.4 Données

- Relief et ortho de la ou des zones choisies (voir §3.6).
- Fiches techniques des moteurs, hélices et batteries modélisés.
- Quelques logs de vrais vols (blackbox) pour la calibration.

---

## 8. Risques principaux

| Risque | Impact | Parade |
|---|---|---|
| Sensation « pas réaliste » malgré la physique | Élevé | Calibrer sur de vrais logs, faire tester par des pilotes tôt (dès la fin de la phase 1) |
| Projet trop ambitieux (tout faire en même temps) | Élevé | Profil A d'abord, une phase à la fois, des critères de fin clairs |
| Latence ou à-coups d'affichage | Moyen | Pas fixe + interpolation ; mesurer la latence dès le MVP |
| Licences des données cartographiques | Moyen | N'utiliser que des données ouvertes, et afficher les crédits |
| Intégration SITL laborieuse (surtout sous Windows) | Moyen | La repousser en phase 4 ; WSL2 ou Linux pour PX4 |
| Grand angle FPV laid ou coûteux | Faible | Shader fisheye ; tester tôt |
| Dépendance à un outil en ligne qui s'est glissée | Faible | Test automatique « réseau coupé » |

---

## 9. Ce qu'il faudra revoir en grandissant

- **Multijoueur en réseau local** (LAN, toujours offline) : il faudra synchroniser des états physiques déterministes.
- **Apprentissage par renforcement** : faire tourner le noyau sans affichage, plus vite que le temps réel. Ça pousse à garder le noyau indépendant de Godot dès le départ.
- **Autres engins** : hexa, aile volante, VTOL. Le noyau doit lire la géométrie des moteurs dans la config, pas la coder en dur.
- **Unreal** si le photoréalisme devient l'objectif, en ne remplaçant que la couche de rendu.
- **Matériel dans la boucle (HITL)** : brancher un vrai contrôleur de vol en USB.

---

## 10. Questions ouvertes (à trancher avant de coder)

1. **Quel profil** en premier : FPV/acro (A), drone photo GPS (B) ou recherche/autonomie (C) ?
2. **Quel OS** pour les utilisateurs : Windows, Linux, les deux ?
3. **Quelle zone réelle** reproduire en premier (et dans quel pays, pour les données) ?
4. **Quel niveau en C++** dans l'équipe ? Sinon, noyau en C# dans Godot (plus simple, un peu moins portable).
5. As-tu accès à un **vrai drone ou à une radio** pour la calibration et les tests ?

---

## Sources consultées

- PX4 – Simulation Gazebo (versions supportées, `make px4_sitl gz_x500`) : https://docs.px4.io/main/en/sim_gazebo_gz/index
- PX4 – Vue d'ensemble de la simulation : https://docs.px4.io/main/en/simulation/index.html
- Annonce de Gazebo Jetty (LTS) : https://discourse.openrobotics.org/t/gazebo-jetty-released/50349
- Notes de version de Gazebo : https://gazebosim.org/docs/latest/release_notes
- Project AirSim (miroir du dépôt, support d'UE5) : https://gitee.com/devai/ProjectAirSim
- Project AirSim et Unreal Engine : https://www.unrealengine.com/en-US/spotlights/microsoft-project-airsim-accelerates-autonomous-flight-with-unreal-engine
- Betaflight – intégration SITL Gazebo (PR #12346) : https://github.com/betaflight/betaflight/pull/12346
- SimITL (enveloppe du SITL Betaflight pour moteurs de jeu) : https://gitee.com/BlueBuger/SimITL
