> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IESLoader.html.md) · [API online](https://threejs.org/docs/pages/IESLoader.html)

*Inheritance: Loader →*

<a id="IESLoader"></a>

# IESLoader

A loader for the IES format.

The loaded texture should be assigned to [IESSpotLight#map](https://threejs.org/docs/pages/IESSpotLight.html#map).

## Code Example

```js
const loader = new IESLoader();
const texture = await loader.loadAsync( 'ies/007cfb11e343e2f42e3b476be4ab684e.ies' );
const spotLight = new THREE.IESSpotLight( 0xff0000, 500 );
spotLight.iesMap = texture;
```

<a id="Import"></a>

## Import

IESLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { IESLoader } from 'three/addons/loaders/IESLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new IESLoader( manager : LoadingManager )

Constructs a new IES loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="type"></a>

### .type : HalfFloatType | FloatType

The texture type.

Default is `HalfFloatType`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded IES texture to the `onLoad()` callback.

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

### .parse( text : string ) : DataTexture

Parses the given IES data.

**text**

The raw IES data.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** THE IES data as a texture.

<a id="Source"></a>

## Source

[examples/jsm/loaders/IESLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/IESLoader.js)
