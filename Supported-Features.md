Guildelines to maintain this list of iTowns features:
- [X] Checked items list supported features.
- [ ] The development of unchecked items is under discussion.
  - [ ] use indentation to list sub-features.
- Please add the relevant ticket number(s) next to each item.
- Please add links to demos/examples illustrating each feature.

# Features

## Visualization

- [X] Heterogeneous data visualization ( DEM, PointClouds, raster, vector…)
- [X] Visualisation by layer
  - [X] Color layer
  - [X] Elevation layer
  - [X] Geoid layer
  - [X] Geometry layer
  - [X] Point cloud layer
- [X] Declaration data protocol by source
- [X] Parser Plugin
- [X] Camera navigation
  - [X] Free camera movement : rotate, pan
  - [X] Zoom in / Zoom out
  - [X] Smooth transitions
  - [X] Keyboard navigation
  - [X] Customization Keyboard
- [X] Globe mode
- [X] Planar mode
- [X] [Stereographic view ( parallax, anaglyph, stereo)](http://www.itowns-project.org/itowns/examples/stereo.html)
- [X] [Post-processing capabilities](http://www.itowns-project.org/itowns/examples/postprocessing.html)
- [X] On-the-fly data loading
- [X] LOD management
- [X] Point Cloud visualization
  - [ ] Eye-dome lighting
  - [ ] Point Cloud smart occlusion management ( hide points behind guessed surfaces)
- [X] Terrain Clamping for Vector data
- [X] Terrain exaggeration
- [X] Horizon box
- [X] Sun simulation
- [X] Geoid grid
- [X] Place camera with geographic data

## Geographic 
- [X] Coordinates class
- [X] Geographic Extent class

## UI & Widgets

- [X] Dat menu widgets
- [X] Picking tool
- [X] Label for WFS, MVT.
- [ ] Distance measurements tool
- [ ] Surface measurements tool
- [ ] Volume measurements tool
- [ ] Annotations

## Packaging and Debug

- [X] Full build system
- [X] NPM packages
- [X] Debug tools : charts, events debugging, bounding boxes, wireframe mode
- [X] Available in JSFiddle ([e.g. a globe example](http://jsfiddle.net/iTownsIGN/zrdgzz26/?utm_source=website&utm_medium=embed&utm_campaign=zrdgzz26))
- [X] Unit test
- [X] Functional test

# Supported protocols and formats

## TileSets and protocols

* [X] 3DTiles tilesets ([#185](https://github.com/iTowns/itowns/pull/185))
* [X] 3DTiles batch table
* [ ] 3DTiles Composite .cmpt
* [X] Potree index
* [X] Drag and dropped local file ([#705](https://github.com/iTowns/itowns/pull/705))

## 2D Rasters

* [X] WMTS
  * [ ] GetCapabilities
* [X] WMS
  * [ ] GetCapabilities ([#594](https://github.com/iTowns/itowns/pull/594))
* [X] WFS
  * [ ] GetCapabilities
* [X] TMS
  * [ ] GetCapabilities

## 2D Vector data

* [X] WFS
  * [ ] GetCapabilities
* [X] Mapbox Vector Tiles
* [X] Label/Text/Symbol
* [X] GPX (XML format for GPS tracks)
* [X] GeoJSON
* [X] SHP
* [X] CSV/VRT
* [X] Pyramidal TIFF
* [ ] 3DTiles Vector data .vctr

## 3D Objects and meshes

* [X] 3DTiles Batched 3D Model .b3dm
* [ ] 3DTiles Instanced 3D Model .i3dm
* [X] formats supported by Three.js ( [List of loaders](https://github.com/mrdoob/three.js/tree/dev/examples/js/loaders) ) 
  * [X] [OBJ](https://threejs.org/docs/examples/loaders/OBJLoader.html)
  * [X] [Collada](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/ColladaLoader.js)
  * [X] [GLTF1](https://threejs.org/docs/examples/loaders/GLTFLoader.html)
  * [X] [GLTF2](https://threejs.org/docs/examples/loaders/GLTFLoader.html)
  * [X] [PRWM](https://threejs.org/docs/examples/loaders/PRWMLoader.html)
  * [X] [TGA](https://threejs.org/docs/examples/loaders/TGALoader.html)
  * [X] [SVG](https://threejs.org/docs/examples/loaders/SVGLoader.html)
  * [X] [PDB](https://threejs.org/docs/examples/loaders/PDBLoader.html)
  * [X] [PCD](https://threejs.org/docs/examples/loaders/PCDLoader.html)
  * [X] [Babylon](https://threejs.org/docs/examples/loaders/BabylonLoader.html)
  * [X] [VTK](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/VTKLoader.js)
  * [X] [VRML](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/VRMLLoader.js)
  * [X] [STL](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/STLLoader.js)
  * [X] [DRACO](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/DRACOLoader.js)
  * [X] [EXR](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/EXRLoader.js)
  * [X] [FBX](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/FBXLoader.js)
  * [X] [GCode](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/GCodeLoader.js)
  * [X] [KMZ](https://github.com/mrdoob/three.js/blob/dev/examples/js/loaders/KMZLoader.js)
* [ ] Quantized Mesh terrain

## Point Clouds

* [X] 3D Tiles Point Cloud (.pnts)
* [X] Potree formats (.bin)
  * [X] Potree 1
  * [X] Potree 2
* [X] [LOPoCS PointCloud Streaming](https://github.com/Oslandia/lopocs)
* [X] [Entwine Point Tile (.ept) format](https://entwine.io/)
* [X] LAZ, LAS formats
* [X] Cloud Optimized Point Cloud [COPC](https://copc.io/)
* [X] Virtual Point Cloud [VPC](https://github.com/PDAL/wrench/blob/main/vpc-spec.md)
* [ ] PLY

## Immersive view

* [ ] Panorama ( 360° ) images
* [X] Projective texturing / Oriented images

## Styles
* [X] Style class
  * [X] fill (color, texture)
  * [X] stroke
  * [X] point
  * [X] label, symbol
* [X] Stylized vector data
* [X] Stylized object 3D
* [X] Properties 
  * [X] css
  * [X] function 
  * [X] Expression Mapbox 

## Others

# Symbolizers

* [X] Rasterization of 2D features into imagery layers
* [X] Visualisation of 2D features as 3D geometries
* [ ] 3D Tiles Declarative styling


