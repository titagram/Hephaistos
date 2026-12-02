> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LWOLoader.html.md) · [API online](https://threejs.org/docs/pages/LWOLoader.html)

*Inheritance: Loader →*

<a id="LWOLoader"></a>

# LWOLoader

A loader for the LWO format.

LWO3 and LWO2 formats are supported.

References:

*   [LWO3 format specification](https://static.lightwave3d.com/sdk/2019/html/filefmts/lwo3.html)
*   [LWO2 format specification](https://static.lightwave3d.com/sdk/2019/html/filefmts/lwo2.html)

## Code Example

```js
const loader = new LWOLoader();
const lwoData = await loader.loadAsync( 'models/lwo/Objects/LWO3/Demo.lwo' );
const mesh = object.meshes[ 0 ];
scene.add( mesh );
```

<a id="Import"></a>

## Import

LWOLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LWOLoader } from 'three/addons/loaders/LWOLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new LWOLoader( manager : LoadingManager )

Constructs a new LWO loader.

**manager**

The loading manager.

**Deprecated:** since r185.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded LWO asset to the `onLoad()` callback.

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

### .parse( iffBuffer : ArrayBuffer, path : string, modelName : string ) : Object

Parses the given LWO data and returns the resulting meshes and materials.

**iffBuffer**

The raw LWO data as an array buffer.

**path**

The URL base path.

**modelName**

The model name.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** An object holding the parse meshes and materials.

<a id="Source"></a>

## Source

[examples/jsm/loaders/LWOLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/LWOLoader.js)
