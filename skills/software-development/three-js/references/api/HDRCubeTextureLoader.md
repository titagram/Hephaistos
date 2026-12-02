> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HDRCubeTextureLoader.html.md) · [API online](https://threejs.org/docs/pages/HDRCubeTextureLoader.html)

*Inheritance: Loader →*

<a id="HDRCubeTextureLoader"></a>

# HDRCubeTextureLoader

A loader for loading HDR cube textures.

## Code Example

```js
const loader = new HDRCubeTextureLoader();
loader.setPath( 'textures/cube/pisaHDR/' );
const cubeTexture = await loader.loadAsync( [ 'px.hdr', 'nx.hdr', 'py.hdr', 'ny.hdr', 'pz.hdr', 'nz.hdr' ] );
scene.background = cubeTexture;
scene.environment = cubeTexture;
```

<a id="Import"></a>

## Import

HDRCubeTextureLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HDRCubeTextureLoader } from 'three/addons/loaders/HDRCubeTextureLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new HDRCubeTextureLoader( manager : LoadingManager )

Constructs a new HDR cube texture loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="hdrLoader"></a>

### .hdrLoader : HDRLoader

The internal HDR loader that loads the individual textures for each cube face.

<a id="type"></a>

### .type : HalfFloatType | FloatType

The texture type.

Default is `HalfFloatType`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( urls : Array.<string>, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback ) : CubeTexture

Starts loading from the given URLs and passes the loaded HDR cube texture to the `onLoad()` callback.

**urls**

The paths/URLs of the files to be loaded. This can also be a data URIs.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

**Returns:** The HDR cube texture.

<a id="setDataType"></a>

### .setDataType( value : HalfFloatType | FloatType ) : HDRCubeTextureLoader

Sets the texture type.

**value**

The texture type to set.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[examples/jsm/loaders/HDRCubeTextureLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/HDRCubeTextureLoader.js)
