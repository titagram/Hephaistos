> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PVRLoader.html.md) · [API online](https://threejs.org/docs/pages/PVRLoader.html)

*Inheritance: Loader → CompressedTextureLoader →*

<a id="PVRLoader"></a>

# PVRLoader

A loader for the PVRTC texture compression format.

## Code Example

```js
const loader = new PVRLoader();
const map = loader.load( 'textures/compressed/disturb_4bpp_rgb.pvr' );
map.colorSpace = THREE.SRGBColorSpace; // only for color textures
```

<a id="Import"></a>

## Import

PVRLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { PVRLoader } from 'three/addons/loaders/PVRLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new PVRLoader( manager : LoadingManager )

Constructs a new PVR loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer, loadMipmaps : boolean ) : CompressedTextureLoader~TexData

Parses the given PVRTC texture data.

**buffer**

The raw texture data.

**loadMipmaps**

Whether to load mipmaps or not. This option is not yet supported by the loader.

**Overrides:** [CompressedTextureLoader#parse](https://threejs.org/docs/pages/CompressedTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/PVRLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/PVRLoader.js)
