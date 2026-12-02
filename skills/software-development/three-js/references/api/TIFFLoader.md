> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TIFFLoader.html.md) · [API online](https://threejs.org/docs/pages/TIFFLoader.html)

*Inheritance: Loader → DataTextureLoader →*

<a id="TIFFLoader"></a>

# TIFFLoader

A loader for the TIFF texture format.

## Code Example

```js
const loader = new TIFFLoader();
const texture = await loader.loadAsync( 'textures/tiff/crate_lzw.tif' );
texture.colorSpace = THREE.SRGBColorSpace;
```

<a id="Import"></a>

## Import

TIFFLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TIFFLoader } from 'three/addons/loaders/TIFFLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new TIFFLoader( manager : LoadingManager )

Constructs a new TIFF loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer ) : DataTextureLoader~TexData

Parses the given TIFF texture data.

**buffer**

The raw texture data.

**Overrides:** [DataTextureLoader#parse](https://threejs.org/docs/pages/DataTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="Source"></a>

## Source

[examples/jsm/loaders/TIFFLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/TIFFLoader.js)
