> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VTKLoader.html.md) · [API online](https://threejs.org/docs/pages/VTKLoader.html)

*Inheritance: Loader →*

<a id="VTKLoader"></a>

# VTKLoader

A loader for the VTK format.

This loader only supports the `POLYDATA` dataset format so far. Other formats (structured points, structured grid, rectilinear grid, unstructured grid, appended) are not supported.

## Code Example

```js
const loader = new VTKLoader();
const geometry = await loader.loadAsync( 'models/vtk/liver.vtk' );
geometry.computeVertexNormals();
const mesh = new THREE.Mesh( geometry, new THREE.MeshLambertMaterial() );
scene.add( mesh );
```

<a id="Import"></a>

## Import

VTKLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VTKLoader } from 'three/addons/loaders/VTKLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new VTKLoader( manager : LoadingManager )

Constructs a new VTK loader.

**manager**

The loading manager.

**Deprecated:** since r184.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded VTK asset to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="parse"></a>

### .parse( data : ArrayBuffer ) : BufferGeometry

Parses the given VTK data and returns the resulting geometry.

**data**

The raw VTK data as an array buffer

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed geometry.

<a id="Source"></a>

## Source

[examples/jsm/loaders/VTKLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/VTKLoader.js)
