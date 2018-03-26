Guildelines to maintain this list of iTowns features:
- [X] Checked items list supported features.
- [ ] The development of unchecked items is under discussion.
  - [ ] use indentation to list sub-features.
- Please add the relevant ticket number(s) next to each item.
- Please add links to demos/examples illustrating each feature.

# Supported protocols

* [X] WMTS
  * [ ] GetCapabilities
* [X] WMS
  * [ ] GetCapabilities ([#594](https://github.com/iTowns/itowns/pull/594))
* [X] WFS
  * [ ] GetCapabilities
* [X] TMS
  * [ ] GetCapabilities
* [X] 3DTiles Tileset hierarchy
* [X] Potree index
* [ ] drag and dropped local file
* [ ] Mapbox Vector Tiles : #182 and #658

# Supported formats

* [X] 3DTiles formats ( #185 )
  * [X] Point Cloud .pnts
  * [X] Batched 3D Model .b3dm
  * [ ] Vector data .vctr
  * [ ] Composite .cmpt
  * [ ] Instanced 3D Model .i3dm
* [X] Potree formats
  * [X] BIN
  * [X] CIN
* [X] GPX (XML format for GPS tracks)
* [ ] LAZ
* [ ] PLY
* [ ] SHP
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

# Supported symbolizers

* [X] Rasterization of 2D features into imagery layers
* [X] Visualisation of 2D features as 3D geometries
* [ ] 3D Tiles Declarative styling
