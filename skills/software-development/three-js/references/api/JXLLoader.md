> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/JXLLoader.html.md) · [API online](https://threejs.org/docs/pages/JXLLoader.html)

*Inheritance: Loader →*

<a id="JXLLoader"></a>

# JXLLoader

Loads HDR JPEG XL images using the browser's native decoder. Produces half-float textures in linear sRGB. Requires float16 Canvas2D, the srgb-linear canvas color space and globalHDRHeadroom.

## Code Example

```js
const texture = await new JXLLoader().loadAsync( 'image.jxl' );
const material = new THREE.MeshStandardMaterial( { emissive: 0xffffff, emissiveMap: texture } );
```

<a id="Import"></a>

## Import

JXLLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { JXLLoader } from 'three/addons/loaders/JXLLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new JXLLoader()

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : function, onError : function ) : DataTexture

Loads a native HDR image into a half-float data texture.

**url**

Image URL.

**onLoad**

Completion callback.

**onProgress**

Download progress callback.

**onError**

Error callback.

**Overrides:** [Loader#load](Loader.md#load)

**Returns:** Placeholder texture, populated after decoding.

<a id="parse"></a>

### .parse( buffer : ArrayBuffer, onLoad : function, onError : function )

Decodes image bytes using the browser, preserving maximum HDR headroom.

**buffer**

JPEG XL bytes.

**onLoad**

Completion callback.

**onError**

Error callback.

**Overrides:** [Loader#parse](Loader.md#parse)

<a id="parseAsync"></a>

### .parseAsync( buffer : ArrayBuffer ) : Promise.<DataTexture> (async)

Async version of [JXLLoader#parse](#parse).

**buffer**

JPEG XL bytes.

**Returns:** Half-float texture in linear sRGB.

<a id="Source"></a>

## Source

[examples/jsm/loaders/JXLLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/JXLLoader.js)
