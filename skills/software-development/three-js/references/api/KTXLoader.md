> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/KTXLoader.html.md) · [API online](https://threejs.org/docs/pages/KTXLoader.html)

*Inheritance: Loader → CompressedTextureLoader →*

<a id="KTXLoader"></a>

# KTXLoader

A loader for the KTX texture compression format.

References:

*   [The KTX File Format and Tools](https://www.khronos.org/opengles/sdk/tools/KTX/)
*   [Babylon.JS khronosTextureContainer.ts](https://github.com/BabylonJS/Babylon.js/blob/master/src/Misc/khronosTextureContainer.ts)

## Code Example

```js
const loader = new KTXLoader();
const map = loader.load( 'textures/compressed/lensflare_ASTC8x8.ktx' )
map.colorSpace = THREE.SRGBColorSpace; // only for color textures
```

<a id="Import"></a>

## Import

KTXLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { KTXLoader } from 'three/addons/loaders/KTXLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new KTXLoader( manager : LoadingManager )

Constructs a new KTX loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer, loadMipmaps : boolean ) : CompressedTextureLoader~TexData

Parses the given KTX texture data.

**buffer**

The raw texture data.

**loadMipmaps**

Whether to load mipmaps or not.

**Overrides:** [CompressedTextureLoader#parse](https://threejs.org/docs/pages/CompressedTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/KTXLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/KTXLoader.js)
