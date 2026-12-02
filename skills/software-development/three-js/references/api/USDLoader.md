> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/USDLoader.html.md) · [API online](https://threejs.org/docs/pages/USDLoader.html)

*Inheritance: Loader →*

<a id="USDLoader"></a>

# USDLoader

A loader for the USD format (USD, USDA, USDC, USDZ).

Supports both ASCII (USDA) and binary (USDC) USD files, as well as USDZ archives containing either format.

## Code Example

```js
const loader = new USDLoader();
const model = await loader.loadAsync( 'model.usdz' );
scene.add( model );
```

<a id="Import"></a>

## Import

USDLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { USDLoader } from 'three/addons/loaders/USDLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new USDLoader( manager : LoadingManager )

Constructs a new USDZ loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded USDZ asset to the `onLoad()` callback.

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

### .parse( buffer : ArrayBuffer | string, path : string, onLoad : function, onError : onErrorCallback ) : Group

Parses the given USDZ data and returns the resulting group.

The returned group is created synchronously, but any referenced textures are loaded asynchronously. Provide `onLoad` to be notified once all textures have finished loading.

**buffer**

The raw USDZ data as an array buffer.

**path**

The URL base path.

Default is `''`.

**onLoad**

Executed once the group and all of its textures are ready.

**onError**

Executed when errors occur.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed asset as a group.

<a id="Source"></a>

## Source

[examples/jsm/loaders/USDLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/USDLoader.js)
