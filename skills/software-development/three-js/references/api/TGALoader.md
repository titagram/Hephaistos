> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TGALoader.html.md) · [API online](https://threejs.org/docs/pages/TGALoader.html)

*Inheritance: Loader → DataTextureLoader →*

<a id="TGALoader"></a>

# TGALoader

A loader for the TGA texture format.

## Code Example

```js
const loader = new TGALoader();
const texture = await loader.loadAsync( 'textures/crate_color8.tga' );
texture.colorSpace = THREE.SRGBColorSpace; // only for color textures
```

<a id="Import"></a>

## Import

TGALoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TGALoader } from 'three/addons/loaders/TGALoader.js';
```

<a id="Constructor"></a>

## Constructor

### new TGALoader( manager : LoadingManager )

Constructs a new TGA loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer ) : DataTextureLoader~TexData

Parses the given TGA texture data.

**buffer**

The raw texture data.

**Overrides:** [DataTextureLoader#parse](https://threejs.org/docs/pages/DataTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/TGALoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/TGALoader.js)
