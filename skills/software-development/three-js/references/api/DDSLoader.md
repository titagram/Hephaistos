> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DDSLoader.html.md) · [API online](https://threejs.org/docs/pages/DDSLoader.html)

*Inheritance: Loader → CompressedTextureLoader →*

<a id="DDSLoader"></a>

# DDSLoader

A loader for the S3TC texture compression format.

## Code Example

```js
const loader = new DDSLoader();
const map = loader.load( 'textures/compressed/disturb_dxt1_nomip.dds' );
map.colorSpace = THREE.SRGBColorSpace; // only for color textures
```

<a id="Import"></a>

## Import

DDSLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DDSLoader } from 'three/addons/loaders/DDSLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new DDSLoader( manager : LoadingManager )

Constructs a new DDS loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer, loadMipmaps : boolean ) : CompressedTextureLoader~TexData

Parses the given S3TC texture data.

**buffer**

The raw texture data.

**loadMipmaps**

Whether to load mipmaps or not.

**Overrides:** [CompressedTextureLoader#parse](https://threejs.org/docs/pages/CompressedTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/DDSLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/DDSLoader.js)
