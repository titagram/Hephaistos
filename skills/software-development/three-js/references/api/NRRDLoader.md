> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NRRDLoader.html.md) · [API online](https://threejs.org/docs/pages/NRRDLoader.html)

*Inheritance: Loader →*

<a id="NRRDLoader"></a>

# NRRDLoader

A loader for the NRRD format.

## Code Example

```js
const loader = new NRRDLoader();
const volume = await loader.loadAsync( 'models/nrrd/I.nrrd' );
```

<a id="Import"></a>

## Import

NRRDLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { NRRDLoader } from 'three/addons/loaders/NRRDLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new NRRDLoader( manager : LoadingManager )

Constructs a new NRRD loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded NRRD asset to the `onLoad()` callback.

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

### .parse( data : ArrayBuffer ) : Volume

Parses the given NRRD data and returns the resulting volume data.

**data**

The raw NRRD data as an array buffer.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed volume.

<a id="setSegmentation"></a>

### .setSegmentation( segmentation : boolean )

Toggles the segmentation mode.

**segmentation**

Whether to use segmentation mode or not.

<a id="Source"></a>

## Source

[examples/jsm/loaders/NRRDLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/NRRDLoader.js)
