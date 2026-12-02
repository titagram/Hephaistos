> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaterialXLoader.html.md) · [API online](https://threejs.org/docs/pages/MaterialXLoader.html)

*Inheritance: Loader →*

<a id="MaterialXLoader"></a>

# MaterialXLoader

A loader for the MaterialX format.

The node materials loaded with this loader can only be used with [WebGPURenderer](WebGPURenderer.md). Besides plain `.mtlx` documents, the loader accepts `.mtlx.zip` archives that bundle a document with its textures.

## Code Example

```js
const loader = new MaterialXLoader().setPath( SAMPLE_PATH );
const { materials } = await loader.loadAsync( 'standard_surface_brass_tiled.mtlx' );
```

<a id="Import"></a>

## Import

MaterialXLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MaterialXLoader } from 'three/addons/loaders/MaterialXLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new MaterialXLoader( manager : LoadingManager )

Constructs a new MaterialX loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="dispose"></a>

### .dispose() : MaterialXLoader

Frees the resources of the last loaded archive.

**Returns:** A reference to this loader.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback, options : Object ) : MaterialXLoader

Starts loading from the given URL and passes the loaded MaterialX asset to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished. Receives the parse result, see [MaterialXLoader#parse](#parse).

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**options**

Parse options, see [MaterialXLoader#parse](#parse).

**Overrides:** [Loader#load](Loader.md#load)

**Returns:** A reference to this loader.

<a id="loadAsync"></a>

### .loadAsync( url : string, onProgress : onProgressCallback | Object, options : Object ) : Promise.<Object>

Async version of [MaterialXLoader#load](#load). The progress callback can be omitted and the parse options passed as the second argument instead.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onProgress**

Executed while the loading is in progress, or the parse options.

**options**

Parse options, see [MaterialXLoader#parse](#parse).

**Overrides:** [Loader#loadAsync](Loader.md#loadAsync)

**Returns:** A Promise that resolves with the parse result.

<a id="parse"></a>

### .parse( text : string, options : Object ) : Object

Parses the given MaterialX document and returns the resulting materials together with the translation log.

**text**

The raw MaterialX data as a string.

**options**

Parse options.

**path**

The base path for resolving resources like textures. Defaults to the loader's path.

**materialName**

Only translate the material with this name. Defaults to all materials.

**uvSpace**

The UV space of the document's textures, `'bottom-left'` or `'top-left'`.

Default is `'bottom-left'`.

**interfaceValidator**

Validates node interfaces, see `createStrictInterfaceValidator()` in `MaterialXInterfaceValidation.js`.

**nodeResolver**

Builds the TSL node of a MaterialX node before the built-in node library. Called with the node and the requested output (`null` for the default output); returns the node, or `null` to leave it to the loader. For channel outputs such as `outx`, the loader takes the channel of the returned node.

**throwOnErrors**

Whether translation errors throw or are only reported in the log.

Default is `true`.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The materials keyed by name and the translation log.

<a id="parseBuffer"></a>

### .parseBuffer( data : ArrayBuffer | Uint8Array | string, url : string, options : Object ) : Object

Parses a raw MaterialX document or a `.mtlx.zip` archive and returns the resulting materials.

**data**

The MaterialX document or archive.

**url**

The URL the data was loaded from, used to resolve relative resource paths.

Default is `''`.

**options**

Parse options, see [MaterialXLoader#parse](#parse).

**Returns:** The parse result, see [MaterialXLoader#parse](#parse).

<a id="Source"></a>

## Source

[examples/jsm/loaders/MaterialXLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/MaterialXLoader.js)
