# Refonte cours Houdini 3D4
Exercice Canyon comme fil directeur

## Objectif
Plan rendu avec *Karma* ou *Renderman*, traveling camera, destruction.
## Contraintes techniques
Utilisation d'un pipeline USD propre
Accent mis sur la propreté et le contrôle
Référencement des fichiers en relatif (*\$JOB*, *\$HIP*)
## Contraintes de conception
### Plans
Trois plans :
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
### Directives pour le décor
Canyon étroit, environnement quasi-désertique, végétation haute rare, végétation rase

## Planning général

| Session |Date| Theme | Notions | Nodes | Application |
| :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| HOU_01a | xx sept 2026 | Gestion de Projet | Structure | - | - |
| HOU_02 Intro | xx oct 2026 | Bases USD | Lop Network, Proxy, Payload | Component Builder | Exemple de *prop* |
| HOU_02a | xx oct 2026 | Asset USD | Variants | Geometry Variant | Plante et Buisson |
| HOU_02b | xx oct 2026 | Terrain | Height Fields | Height fields nodes | Modélisation du Canyon |
| HOU_03 | xx oct 2026 | Modé Rochers | Proceduralism | Voronoï, UVs | Génération Asset Rochers |
| HOU_04a | xx nov 2026 | Modé Pont | Proceduralism | Nodes Usuels | Refléxion et modélisation |
| HOU_04b | xx nov 2026 | Modé Pont | User parameters | - | Finalisation modé |
| HOU_04b | xx nov 2026 | Scattering | Orient | Mask by Features, Attribute Combine, Attrib.Randomize | Scatter plantes et rochers |
| HOU_05 | xx nov 2026 | RBD Sim | Active/Inactive | RBD Configure | Chute du Bloc |
| HOU_05 | xx nov 2026 | RBD Sim | Constraints | RBD Constraints from Rules | Destruction du pont |
| HOU_06 | xx nov 2026 | KineFX | DAG, Skeleton | Skining nodes | Rig arbres |
| HOU_06 | xx nov 2026 | Vellum & KineFX | Vellum  Constraints | Hair Constraints, Bone Deform | Animation de la végétation impactée |




## Structure de fichiers du Projet
Créer sous *Windows* une structure de répertoires pour le projet. Les différents fichiers seront générés au fur et à mesure de l'avancement du projet.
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
                - `render`
                    - `denoise`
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

## Asset USD avec *Component Builder*
Construction d'assets à partir de modèles récupérés sur des sites internets proposant des éléments gratuits :
- Gscatter (végétation rase);
- Polyhaven (buissons et props).

## Terrain : Height Fields
Modélisation d'un Canyon étroit aux pentes escarpées, avec un chemin qui change de côté
- Boucher visuellement le fond (courbure du canyon, éboulement, barrage ?)
- Base mesh sculpté (pas de devers !)
- Placement de blocs géométriques simples
- Projection sur *Height Field*
- Ajout de détails (noise, avec masques)
- Erosion simple
- Ajout de dévers (méthode Jacob Klaunberg - FMX)
- Ajustements manuels pour faciliter le placement du pont

## Modélisation procédurale
### Blocs de rocher
#### Modélisation
**Sphere, PNoise, Iso Offset, Scatter, Voronoï Fracture**
Boucle **ForEach** :
- **Remesh, PNoise** (high freq), **Labs AutoUVs**
#### Préparation au Texturing
- Placement sur grille -> Export pour Substance (`.usd` ou `.obj`)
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
