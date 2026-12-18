# Terrains prêts à importer, utilisables hors ligne — simulateur de drone UE 5.8

> Date : 18 décembre 2026. Complète `propositions-unreal-5.8.md`.
> ✅ = vérifié aujourd'hui sur une source officielle (liens en fin de document). ⚠️ = non confirmé, ou avis personnel.

---

## Réponse courte

**Oui, il en existe beaucoup.** Elles se rangent en trois familles :

1. **Des environnements Unreal prêts à l'emploi** sur Fab : on les télécharge une fois, puis ils vivent dans le projet et fonctionnent sans internet.
2. **Des terrains réels** tirés de données d'altitude ouvertes (Copernicus, dans le monde entier). On les convertit en heightmap et on les importe comme Landscape.
3. **Ton propre terrain** : photogrammétrie à partir de photos de drone (OpenDroneMap, RealityScan) ou génération procédurale (Gaea).

**Règle « offline » :** il faut internet **une seule fois** pour récupérer les données (compte Epic pour Fab). Ensuite, tout est local.

**À exclure** pour un simulateur hors ligne : Cesium World Terrain, les autres assets de Cesium ion et les Google Photorealistic 3D Tiles. Ils sont diffusés en streaming et ne sont pas disponibles hors ligne (✅ FAQ Cesium).

---

## 1. Environnements prêts à l'emploi sur Fab

Vérifié le 18/12/2026 avec l'**API officielle Fab pour agents**, qui interroge le catalogue en direct ✅.

### 1.1 Megascans : tout est gratuit

- **Ce qui est gratuit** : les **23 207 fiches** du vendeur « Quixel Megascans » sortent toutes avec le filtre « gratuit ». Cela représente 11 053 matériaux, 9 412 modèles 3D, 2 223 décalques et 519 brushes ✅.
- **Usage** : ce sont les briques pour « habiller » un terrain (rochers, sols, végétation, débris).
- **Licence Fab Standard** ✅ :
  - usage commercial ou privé autorisé, ainsi que la modification ;
  - tu peux distribuer ton simulateur avec ces assets intégrés ;
  - ils s'utilisent aussi hors d'Unreal ;
  - pas de crédit obligatoire ;
  - interdit : revendre ou redistribuer les assets seuls.
- ⚠️ Je n'ai pas pu lire l'annonce Quixel elle-même (quixel.com n'est pas autorisé dans cet environnement). La gratuité est constatée dans le catalogue Fab, pas dans le texte de l'annonce.

### 1.2 Environnements et terrains compatibles UE 5.8 (versions lues sur chaque fiche)

| Contenu | Éditeur | Type | Versions UE | Intérêt pour le drone | Licence gratuite |
|---|---|---|---|---|---|
| **FREE 4x4km Coastal Landscape Sample** | FreshCan | pack d'assets | 5.4 → 5.8 | Paysage côtier de 4×4 km avec son matériau : idéal pour un premier terrain d'entraînement | Personal + Professional ✅ |
| **Electric Dreams Env** | Epic Games | projet complet | 5.2 → 5.9 | Jungle dense générée en PCG à partir d'assets Quixel : parfait pour le FPV entre les arbres | Personal + Professional ✅ |
| **City Sample** | Epic Games | projet complet | 5.0 → 5.9 | Ville de *The Matrix Awakens* (World Partition, Nanite). La 5.8 ajoute des primitives de bâtiments que des LLM peuvent assembler via Unreal MCP | Personal + Professional ✅ |
| **[FREE] Mountain Tops** | Arghanion's Puzzlebox | pack d'assets | 5.3 → 5.9 | Sommets montagneux, auto-material, neige procédurale | Personal seulement (Professional payant) ✅ |
| **StampIT! Collection – FREE Examples** | Rowlan | pack d'assets | 4.20 → 5.8 | Plus de 50 heightmaps HD : montagnes, canyons, falaises, îles, plages, désert | Personal + Professional ✅ |
| **Background Mountain Heightmaps** | GraticaStudios | pack d'assets | 5.8 | 12 heightmaps 4K (pas encore d'avis) | Personal seulement ✅ |
| **Utopian City** | GeorgeShachnev | pack d'assets | 4.18 → 5.8 | Ville modulaire « brutaliste », plus légère que City Sample | Personal seulement ✅ |

**À éviter pour la 5.8**, d'après les versions déclarées sur Fab :

- *Valley of the Ancient* : déclaré de 5.0 à **5.7** ✅. Il s'ouvrira peut-être en 5.8, mais ce n'est pas annoncé.
- *Open World Demo Collection* (jusqu'à 5.2) et *Landscape Mountains* (jusqu'à 4.24) : trop anciens.

**Remarques :**

- **Niveaux de licence** : la page de licence Fab indique que les niveaux Personal et Professional donnent les **mêmes droits** ✅. ⚠️ Le seuil de revenus du niveau Personal n'apparaît pas dans la partie de la page que j'ai pu lire (le contrat complet est chargé en JavaScript). Pour les contenus marqués « Personal seulement », vérifie le seuil sur fab.com avant tout usage commercial.
- **Performance** ⚠️ (avis personnel) : sur une RTX 2000 Ada à 8 Go de VRAM, City Sample et Electric Dreams risquent d'être lourds. Commence par le paysage côtier de 4×4 km.

### 1.3 Bonus : Claude Code peut installer des contenus Fab

D'après l'annonce Fab du **15 décembre 2026** ✅ :

- **Fab est un toolset d'Unreal MCP**, disponible dans **UE 5.8**, activé par défaut.
- **Ce que peut faire l'agent** (Claude Code connecté à l'éditeur) :
  - chercher dans le catalogue avec des filtres ;
  - vérifier la compatibilité avec ton projet ;
  - installer dans le projet ouvert un contenu de ta bibliothèque.
- **Limites** :
  - pas d'achat ni d'ajout à la bibliothèque, qui se font sur fab.com ;
  - la première acceptation d'une licence se fait dans le plugin Fab.

Exemple de demande : *« trouve un pack de végétation gratuit compatible 5.8 et ajoute-le au projet »*.

---

## 2. Terrains réels à partir de données d'altitude ouvertes

### 2.1 Copernicus DEM (monde entier, gratuit)

| Point | Détail | |
|---|---|---|
| Couverture | **GLO-30** (30 m) et **GLO-90** (90 m) : monde entier, **licence gratuite** | ✅ |
| Nature de la donnée | **Modèle numérique de surface (MNS)** : il inclut **les bâtiments et la végétation**. Une forêt apparaît comme une bosse, pas comme des arbres | ✅ |
| Europe à 10 m | EEA-10 : réservé à certaines catégories d'utilisateurs | ✅ |
| Téléchargement sans compte | Bucket public AWS `s3://copernicus-dem-30m/` : GeoTIFF optimisés, dalles de 1°×1° (3 600 × 3 600 px sous 50° de latitude) | ✅ |
| Téléchargement avec compte | Copernicus Data Space Ecosystem (navigateur, API, accès en masse) | ✅ |
| Mention obligatoire si tu diffuses une version modifiée | *« produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. »* | ✅ |

**Usage conseillé** ⚠️ (avis personnel) : 30 m par pixel suffisent pour une grande zone de vol ou un relief en arrière-plan. C'est **trop grossier pour du FPV au ras du sol**. Pour le détail près du sol, il faut un LiDAR national ou ta propre photogrammétrie (section 4).

**Données nationales (ex. IGN en France : RGE ALTI, LiDAR HD, BD ORTHO)** ⚠️ : non vérifiées. Le site IGN redirige vers cartes.gouv.fr, qui n'est pas autorisé dans cet environnement. Dis-moi quelle zone tu veux reproduire et je vérifierai la source officielle du pays concerné.

### 2.2 Import dans Unreal 5.8 (doc Epic) ✅

- **Formats acceptés** : PNG 16 bits en niveaux de gris, `.r8`, `.r16`, et `.raw` accompagné d'un fichier JSON qui décrit la largeur, la hauteur et la profondeur.
- **Grands terrains** : utiliser World Partition et des heightmaps en dalles nommées `nom_x0_y0.png`. Unreal propose alors d'importer toutes les dalles.
- **Échelle Z** = hauteur max du heightmap (m) × 100 × 0,001953125.
  Exemple : un relief de 1 200 m donne 1 200 × 100 × 0,001953125 = **234,375**.
- **Échelle X/Y** = distance entre deux sommets, en cm. Pour une donnée à 30 m : **3000**.
- **Tailles recommandées** par Epic :

| Taille (sommets) | Composants | Surface avec 30 m entre sommets |
|---|---|---|
| 8129 × 8129 | 1024 (le maximum conseillé par Epic) | ~244 km |
| 4033 × 4033 | 1024 | ~121 km |
| 2017 × 2017 | 256 | ~60 km |
| 1009 × 1009 | 64 | ~30 km |

  La dernière colonne est mon calcul.

- **Conversion du GeoTIFF Copernicus** en PNG 16 bits ou RAW : il faut un outil SIG comme GDAL ou QGIS. ⚠️ Je n'ai pas lu leur documentation officielle ici.
- **Plugin GeoReferencing (Epic)** : il relie la scène à de vraies coordonnées (latitude/longitude, UTM). C'est utile pour un capteur GPS cohérent et, plus tard, pour les ponts SITL PX4/ArduPilot. Il faut choisir un système de coordonnées (CRS) ✅.

---

## 3. Cesium for Unreal en local (sans ion ni Google) ✅

- **Depuis le disque** : `Cesium3DTileset` → Source « From URL ». Indique le chemin du `tileset.json` sous la forme `file:///C:/Mon%20Projet/Data/tileset.json` (barres obliques `/`, espaces remplacés par `%20`).
- **Depuis un serveur local** : `http://localhost:port/...`. Pour l'imagerie TMS, pointe vers `tilemapresource.xml`.
- **Contenus ion** : Cesium World Terrain et Cesium OSM Buildings **ne sont pas téléchargeables**. Seuls tes propres assets envoyés sur ion peuvent être récupérés (fonction Archive), ce qui passe par une étape en ligne.
- **Intérêt** : afficher des données 3D Tiles produites par photogrammétrie, en restant hors ligne. ⚠️ Il faut un outil de conversion vers 3D Tiles, non vérifié ici.

---

## 4. Créer ton propre terrain

| Outil | Ce que dit la source officielle | Pour le simulateur |
|---|---|---|
| **OpenDroneMap (ODM)** | Libre. À partir de photos, il produit orthophotos, MNS, **MNT (terrain nu)**, modèles 3D texturés et nuages de points classés. Fonctionne sous Docker ou nativement sous Windows. Des jeux de photos d'exemple sont fournis ✅ | Tu survoles un vrai terrain avec un drone et tu le rejoues dans le simulateur. Le MNT sert de heightmap, l'orthophoto de texture |
| **RealityScan (Epic)** | Gratuit pour les étudiants, les enseignants et les structures sous 1 M$ de revenus annuels ; installé via l'Epic Games Launcher (onglet RealityScan) ✅. ⚠️ Liste des formats d'export non lue sur la page officielle | Scans très détaillés d'un site ou d'objets, importés en glTF/FBX (`File > Import Into Level`, doc Epic glTF ✅) |
| **Gaea 3.0** (QuadSpinner, sorti le 11/12/2026) | **Community : gratuit, jusqu'à 1K**. Indie : 99 $, jusqu'à 8K, Gaea2Unreal (revenus < 100 k$). Professional : 199 $, 16K et mondes en dalles ✅ | Reliefs réalistes avec érosion. Le pont officiel **Gaea2Unreal** importe la heightmap et les weightmaps de matériaux |

---

## 5. Nouveauté 5.8 : Mesh Terrain (expérimental) ✅

- **Ce que c'est** : un terrain à base de maillage.
- **Ce qu'il permet** : surplombs, tunnels, falaises verticales et résolution variable (plus fine sur les zones importantes), avec des modificateurs non destructifs et le PCG.
- **Ambition d'Epic** : remplacer à terme le Landscape classique, fondé sur les heightmaps.
- **Recommandation** ⚠️ : rester sur le **Landscape classique** pour l'instant. C'est lui que décrit la procédure d'import de heightmap que j'ai lue, et Mesh Terrain est encore expérimental. À reconsidérer pour des tunnels ou des grottes en FPV.

---

## 6. Si tu utilises Project AirSim

Une scène géographique se charge avec `scene-type: CustomGIS` et `tiles-dir`, qui pointe vers des dalles **glb/glTF** ✅.

---

## 7. Proposition pour le projet

1. **Tout de suite** : télécharger *FREE 4x4km Coastal Landscape Sample* et l'habiller avec quelques Megascans. Tu as ainsi une première carte de vol ouverte, légère et 100 % hors ligne.
2. **Ensuite** : une carte FPV « forêt » à partir d'*Electric Dreams* (à alléger si besoin) et une carte « ville » (*Utopian City*, plus légère que City Sample).
3. **Un vrai lieu** : Copernicus GLO-30, plus le plugin GeoReferencing, plus un habillage Megascans. Les coordonnées GPS seront cohérentes pour les futurs ponts SITL.
4. **Ton terrain à toi** : photos de drone, puis OpenDroneMap ou RealityScan, puis import. C'est l'idéal pour t'entraîner sur ton propre spot.
5. **Dans le menu hangar** : comme pour les drones, une fiche de données par carte (par exemple `UMapDefinition`) pour choisir **le terrain en même temps que le drone**.

---

## 8. Points ouverts

- **Quelle zone géographique** veux-tu reproduire ? Cela détermine la source LiDAR et l'orthophoto nationale à vérifier.
- **Usage commercial prévu ?** Il faut alors vérifier le seuil du niveau Personal de Fab pour les contenus marqués « Personal seulement ».
- **Test de performance** du paysage côtier sur ta RTX 2000 Ada, avant de choisir des cartes plus lourdes.

---

## Sources officielles lues (18/12/2026)

- **Epic, documentation UE 5.8** :
  - *Importing and Exporting Landscape Heightmaps* — https://dev.epicgames.com/documentation/unreal-engine/importing-and-exporting-landscape-heightmaps-in-unreal-engine?application_version=5.8
  - *Landscape Technical Guide* — https://dev.epicgames.com/documentation/unreal-engine/landscape-technical-guide-in-unreal-engine?application_version=5.8
  - *Mesh Terrain* — https://dev.epicgames.com/documentation/unreal-engine/mesh-terrain-in-unreal-engine?application_version=5.8
  - *Georeferencing a Level* — https://dev.epicgames.com/documentation/unreal-engine/georeferencing-a-level-in-unreal-engine?application_version=5.8
  - *Importing glTF Files* — https://dev.epicgames.com/documentation/unreal-engine/importing-gltf-files-into-unreal-engine?application_version=5.8
  - *Samples and Tutorials* — https://dev.epicgames.com/documentation/unreal-engine/samples-and-tutorials-for-unreal-engine?application_version=5.8
  - Notes de version 5.8 (Mesh Terrain, Landscape)
- **Fab** :
  - licence Fab Standard — https://www.fab.com/eula
  - annonce « Fab meets your AI agent » (15/12/2026) — https://www.fab.com/o/news/fab-meets-your-ai-agent-search-and-install-assets-through-unreal-mcp
  - API agents (`llms.txt`) — https://www.fab.com/llms.txt
  - fiches : Electric Dreams Env, City Sample, FREE 4x4km Coastal Landscape Sample, Mountain Tops, StampIT! Examples, Background Mountain Heightmaps, Utopian City, Valley of the Ancient (pages `https://www.fab.com/listings/<id>`)
- **Copernicus** :
  - fiche COP-DEM (licence et mentions) — https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM
  - bucket public AWS — https://copernicus-dem-30m.s3.amazonaws.com/readme.html
- **Cesium** :
  - FAQ « How do I load tilesets offline? » — https://cesium.com/learn/unreal/unreal-faq/
  - tutoriel *Adding Datasets* — https://cesium.com/learn/unreal/unreal-datasets/
- **RealityScan** — https://www.realityscan.com/en-US/download
- **Gaea** :
  - éditions — https://quadspinner.com/order#editions
  - téléchargement — https://quadspinner.com/Download
  - Unreal — https://quadspinner.com/solutions/unreal-engine
- **OpenDroneMap** :
  - ODM — https://opendronemap.org/odm/
  - jeux de données — https://opendronemap.org/odm/datasets/
- **Project AirSim**, *GIS Scenes* — https://iamaisim.github.io/ProjectAirSim/gis_scenes.html
- **Non lus** (site non autorisé ici) : annonce Quixel sur quixel.com, IGN (cartes.gouv.fr), GDAL/QGIS.
