> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/KMZLoader.html.md) · [API online](https://threejs.org/docs/pages/KMZLoader.html)

*Inheritance: Loader →*

<a id="KMZLoader"></a>

# KMZLoader

A loader for the KMZ format.

## Code Example

```js
const loader = new KMZLoader();
const kmz = await loader.loadAsync( './models/kmz/Box.kmz' );
scene.add( kmz.scene );
```

<a id="Import"></a>

## Import

KMZLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { KMZLoader } from 'three/addons/loaders/KMZLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new KMZLoader( manager : LoadingManager )

Constructs a new KMZ loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded KMZ asset to the `onLoad()` callback.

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

### .parse( data : ArrayBuffer ) : Object

Parses the given KMZ data and returns an object holding the scene.

**data**

The raw KMZ data as an array buffer.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed KMZ asset.

<a id="Source"></a>

## Source

[examples/jsm/loaders/KMZLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/KMZLoader.js)
