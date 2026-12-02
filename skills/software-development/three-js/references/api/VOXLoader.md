> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VOXLoader.html.md) · [API online](https://threejs.org/docs/pages/VOXLoader.html)

*Inheritance: Loader →*

<a id="VOXLoader"></a>

# VOXLoader

A loader for the VOX format.

## Code Example

```js
const loader = new VOXLoader();
const result = await loader.loadAsync( 'models/vox/monu10.vox' );
scene.add( result.scene.children[ 0 ] );
```

<a id="Import"></a>

## Import

VOXLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VOXLoader } from 'three/addons/loaders/VOXLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new VOXLoader()

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded VOX asset to the `onLoad()` callback.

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

### .parse( buffer : ArrayBuffer ) : Object

Parses the given VOX data and returns the result object.

**buffer**

The raw VOX data as an array buffer.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed VOX data with properties: chunks, scene.

<a id="Source"></a>

## Source

[examples/jsm/loaders/VOXLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/VOXLoader.js)
