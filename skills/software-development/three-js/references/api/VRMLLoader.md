> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VRMLLoader.html.md) · [API online](https://threejs.org/docs/pages/VRMLLoader.html)

*Inheritance: Loader →*

<a id="VRMLLoader"></a>

# VRMLLoader

A loader for the VRML format.

## Code Example

```js
const loader = new VRMLLoader();
const object = await loader.loadAsync( 'models/vrml/house.wrl' );
scene.add( object );
```

<a id="Import"></a>

## Import

VRMLLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VRMLLoader } from 'three/addons/loaders/VRMLLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new VRMLLoader( manager : LoadingManager )

Constructs a new VRML loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded VRML asset to the `onLoad()` callback.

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

### .parse( data : string, path : string ) : Scene

Parses the given VRML data and returns the resulting scene.

**data**

The raw VRML data as a string.

**path**

The URL base path.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed scene.

<a id="Source"></a>

## Source

[examples/jsm/loaders/VRMLLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/VRMLLoader.js)
