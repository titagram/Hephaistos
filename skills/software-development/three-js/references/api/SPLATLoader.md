> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SPLATLoader.html.md) · [API online](https://threejs.org/docs/pages/SPLATLoader.html)

*Inheritance: Loader →*

<a id="SPLATLoader"></a>

# SPLATLoader

A loader for standard fixed-width Gaussian splat `.splat` files.

This loader decodes the format into `BufferGeometry` for use with `GaussianSplat`. Each 32-byte row stores center, scale, color and rotation data for one splat.

## Code Example

```js
const loader = new SPLATLoader();
const data = await loader.loadAsync( './models/gsplat/example.splat' );
scene.add( new GaussianSplat( data ) );
```

<a id="Import"></a>

## Import

SPLATLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SPLATLoader } from 'three/addons/loaders/SPLATLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new SPLATLoader( manager : LoadingManager )

Constructs a new Gaussian splat loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded splat data to the `onLoad()` callback.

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

Parses the given fixed-width `.splat` data.

**buffer**

The raw `.splat` file as an array buffer.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed splat geometry.

<a id="Source"></a>

## Source

[examples/jsm/loaders/SPLATLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/SPLATLoader.js)
