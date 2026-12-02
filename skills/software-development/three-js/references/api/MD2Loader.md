> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MD2Loader.html.md) · [API online](https://threejs.org/docs/pages/MD2Loader.html)

*Inheritance: Loader →*

<a id="MD2Loader"></a>

# MD2Loader

A loader for the MD2 format.

The loader represents the animations of the MD2 asset as an array of animation clips and stores them in the `animations` property of the geometry.

## Code Example

```js
const loader = new MD2Loader();
const geometry = await loader.loadAsync( './models/md2/ogro/ogro.md2' );
const animations = geometry.animations;
```

<a id="Import"></a>

## Import

MD2Loader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MD2Loader } from 'three/addons/loaders/MD2Loader.js';
```

<a id="Constructor"></a>

## Constructor

### new MD2Loader( manager : LoadingManager )

Constructs a new MD2 loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded MD2 asset to the `onLoad()` callback.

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

### .parse( buffer : ArrayBuffer ) : BufferGeometry

Parses the given MD2 data and returns a geometry.

**buffer**

The raw MD2 data as an array buffer.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed geometry data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/MD2Loader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/MD2Loader.js)
