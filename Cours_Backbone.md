# Refonte cours Houdini 3D4
Exercice Canyon comme fil directeur

## Objectif
Rendre une séquence d'une vingtaine de secondes avec *Karma* ou *Renderman*.
## Contraintes
### Techniques
Utilisation d'un pipeline USD propre
Accent mis sur la propreté et le contrôle
Référencement des fichiers en relatif (*\$JOB*, *\$HIP*)
### Contraintes de conception
#### Plans
Une séquence de trois plans :
1. Establishing
    - Ouverture au noir
    - Léger mouvement de caméra (travelling avant)
    - +/- 5 sec.
2. Détachement du bloc et début de la chute
    - Cut
    - Caméra fixe
    - +/- 3 sec.
3. Impact sur le pont
    - Camera libre (pas d'excès !)
    - +/- 8 sec.
    - Fondu au noir.
#### Directives pour le décor
Canyon étroit, environnement quasi-désertique, végétation haute rare, végétation rase.
En plus des rochers, de la végétation et du pont, d'autres éléments peuvent être ajoutés librement pour préciser le contexte.

---

## Planning général

| Session |Date| Theme | Notions | Nodes | Application |
| :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| HOU_01a | xx sept 2026 | Gestion de Projet | Structure de projet, principes de l'USD, pipeline FX | - | - |
| HOU_02 Intro | xx oct 2026 | Bases USD | Lop Network, Proxy, Payload | Component Builder | Exemple de *prop* |
| HOU_02a | xx oct 2026 | Asset USD | Variants | Geometry Variant | Plante et Buisson |
| HOU_02b | xx oct 2026 | Terrain | Height Fields | Height fields nodes | Modélisation du Canyon |
| HOU_03  | xx oct 2026 | Modé Rochers | Proceduralism | Voronoï, UVs | Génération Asset Rochers |
| HOU_04a | xx nov 2026 | Modé Pont | Proceduralism | Nodes Usuels | Refléxion et modélisation |
| HOU_04b | xx nov 2026 | Modé Pont | User parameters | - | Finalisation modé |
| HOU_04b | xx nov 2026 | Scattering | Orient | Mask by Features, Attribute Combine, Attrib.Randomize | Scatter plantes et rochers |
| HOU_05a | xx nov 2026 | RBD Sim | Active/Inactive | RBD Configure | Chute du Bloc |
| HOU_05b | xx déc 2026 | RBD Sim | Constraints | RBD Constraints from Rules | Destruction du pont |
| HOU_06a | xx déc 2026 | KineFX | DAG, Skeleton | Skining nodes | Rig arbres |
| HOU_06b | xx déc 2026 | Vellum & KineFX | Vellum  Constraints | Hair Constraints, Bone Deform | Animation de la végétation impactée |


---

## Structure de fichiers du Projet
Créer sous *Windows* une structure de répertoires pour le projet. Dans un premier temps, créer la structure vide : les différents fichiers listés le sont à titre d'exemple ; ils seront évidemment générés au fur et à mesure de l'avancement du projet.
- `Canyon`
    - `houdini`
        - *asset_building.hip*
        - *canyon_set.hip*
        - `sims`
            - *rbd_sim.hip*
            - *vegetation_sim.hip*
    - `ressources`
        - `photo_ref`
        - `modeles_3D`
    - `substance`
        - Un répertoire par asset à texturer
    - `usd`
        - `assets`
            - `vegetation`
                - `asset_buisson`
                    - `textures`
                    - *asset_buisson.usda*
                    - *payload.usd*
                    - *geo.usd*
                    - *mtl.usd*
                - `asset_herbe`
                    - ...
            - `pont`
            - `rochers`
        - `set`
            - *set_canyon.usd*
            - *light_template.usd*
            - `geo`
                - *rocher_dup_points.usd*
                - *buisson_dup_points.usd*
                - etc.
        - `shots`
            - `sh_01`
                - *sh_01.hip*
                - `geo`
                    - *sh_01_rbdsim.abc*
                    - ou séquence de fichiers :
                        - `rbdsim`
                            *rbdsim_###.usd*
                - `render`
                    - *sh_01_render_####.exr*
                    - `denoise`
                        - *sh_01_denoise_####.exr*
            - `sh_02`
                - *sh_02.hip*
                - `geo`
                - `render`
                    - `denoise`
            - `sh_03`
                - *sh_03.hip*
                - `geo`
                - `render`
                    - `denoise`

---

## Asset USD avec *Component Builder*
Construction d'assets à partir de modèles récupérés sur des sites internets proposant des éléments gratuits :
- Polyhaven (buissons et props) ;
- Gscatter (végétation rase).

### Principe de génération d'un asset USD
Pour un asset simple, sans *variants*, la procédure est très simple.
Dans le contexte LOP (*Layer Operator*), c'est à dire dans un LOP Net depuis Houdini, ou directement dans Solaris (*stage*), utiliser le *Tab Menu* pour créer un ***Component Builder***.
#### Component Builder
Les nodes de la structure ***Component Builder*** permettent de préparer simplement un asset USD tout en respectant les bonnes pratiques, qui garantissent des performances maximales et des imports sans surprise.
#### Géométrie
Pour la géométrie, entrer dans  le ***Component Geometry***. Le contexte redevient celui d'Houdini.
- Importer la géométrie. Si nécessaire, effectuer un ***Unpack*** (source Alembic) ou un ***Unpack USD to Polygons*** (source USD), afin de bien travailler avec des primitives géométriques (et non des objets *packés*); En cas de doute, il est possible d'utiliser le node ***Convert***, mais ce dernier offre moins de contrôle sur la conservation des informations présentes dans la géométrie
- Le cas échéant, séparer les différentes versions à l'aide de nodes ***Split*** ou ***Delete***
- Au besoin, utiliser l'attribut de primitive *name* pour définir la structure interne de la géométrie (équivalent USD des *groupes* et des *selection set* de Maya). 
#### Shaders
Pour les shaders, entrer dans le ***Material Library***, créer et renommer un USD MaterialX Builder, entrer dedans et préparer le shader de façon conventionnelle.
#### Export
Le node Whatsisnamealready? permet de définir le nom et quelques autres réglages de l'asset.
< A FINALISER >
Exporter l'asset, et le charger via un ***Asset Reference*** pour vérifier que tout fonctionne correctement.
### Spécificités des différents fournisseurs de modèle
#### Polyhaven
Les modèles du site *Polyhaven* consistent en un fichier géométrique au format FBX accompagné d'une série de textures (*diffuse*, *roughness*, *normal*, etc.).
Le fichier géométrique ne contient généralement qu'une seule version de la géométrie, la construction de l'asset USD est donc très simple.

#### GScatter
Les modèles du site *GScatter* sont plus complexes, puisque le fichier géométrique contient généralement trois versions du même objet, avec des densité polygonales décroissantes (LOD, pour *Level of Detail*).
Il faut donc dans un premier temps identifier les primitives de chacune des versions, généralement grâce à l'attribut de primitive *path*, et ne conserver que les deux extrêmes (le plus détaillé, et le plus léger). Le modèle *High* servira pour la version *render* de l'asset USD, et le modèle *Low* pour le proxy. 

---

## Terrain : Height Fields
Modélisation d'un Canyon étroit aux pentes escarpées, avec un chemin qui change de côté.
Le principe est de créer un base mesh grossier, puis de le convertir en *Height Field* afin d'utiliser des outils avancés de génération de terrain.
### Base Mesh et Sculpt
Dans le contexte SOP (*Surface Operator*), démarrer avec un grille de 100x50m, relativement subdivisée (*rows*=100, *columns*=200)
Utiliser le code VEX suivant dans un ***point Wrangle*** pour "plier" le plan :
> v@P.y = abs(v@P.x)

Ajouter un node ***Sculpt*** et affiner la topographie du terrain.
Ajouter à loisir des gros blocs de géométrie (cubes déformés) si besoin.
Attention à ne pas générer de devers, car le *Height Field* n'en tiendra pas compte.
### Height Fields
- Boucher visuellement le fond (courbure du canyon, éboulement, barrage ?)
- Projection de la géométrie sur un *Height Field*
- Ajout de détails (noise, avec masques)
- Erosion simple
- Ajout de dévers (méthode Jacob Klaunberg - FMX)
- Ajustements manuels pour faciliter le placement du pont

## Modélisation procédurale
### Blocs de rocher
#### Modélisation
**Sphere, PNoise, Iso Offset, Scatter, Voronoï Fracture**
Boucle **ForEach** :
- **Match Size, Remesh, PNoise** (high freq, low amp), **Labs AutoUVs**
#### Préparation au Texturing
- Répartition sur une grille -> Export pour *Substance Painter* (`.usd` ou `.obj`)
#### Export USD avec *Variants*
- Génération d'un asset USD avec *Variants* (plus export des *variants* individuels pour simplifier le scattering)

### Pont
> Modélisation procédurale avec contrôles utilisateur

Au choix :
- Pont en rondins et planches grossières ;
- Pont de pierre moyenageux.
Le système procédural doit permettre le placement dynamique sur le terrain (longueur, largeur, contacts au sol)

## Scattering
> Habillage du terrain avec les rochers et la végétation

Scattering dans Houdini pour visualisation et réglages.
Travailler indépendamment les abords du pont pour masquer les raccords.
Export de nuages de points pour réplication ultérieure du process de scattering dans Solaris

## RBD

### Chute d'un bloc de rocher
> Un bloc de rocher se détache et commencer à rouler

Définir l'élément déclencheur :
- Hasard (simple);
- Action délibérée (plus complexe à mettre en scène).
### Destruction du pont.
> Le bloc tombe sur le pont et le détruit

Utilisation du node *Debris Source* :
- Génération de débris secondaires ;
- Nuage de points animés pour la poussière (*Smoke Solver*)
### Interaction avec la végétation
Extraction de la végétation haute impactée -> simu Vellum ultérieure

## Végétation animée
Vellum - Kine FX
### Skeleton
Contruction d'un skeleton pour animer l'arbre
- Méthode procédurale, avec *Wrangle* fourni (explications du code en annexe pour les "techs")
- Notion de Directed Acyclic Graph (DAG)
### Skining
Skin avec *Joint Biharmonic* et resampling du skeleton (nom du node ?)
### Simu Vellum
Hair Constraint
RBD précédent en collider

## Smoke Solver 
Génération de poussière
Volume Rasterize Attribute (density, velocity)

## Solaris
### Set Dress
Référence du pont
Instanciation de la végétation fixe et des rochers
### Assembly
Génération du scenegraph
### Lighting
### Rendering
### Denoise
## Da Vinci Resolve
