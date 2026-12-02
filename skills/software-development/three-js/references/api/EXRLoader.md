> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EXRLoader.html.md) · [API online](https://threejs.org/docs/pages/EXRLoader.html)

*Inheritance: Loader → DataTextureLoader →*

<a id="EXRLoader"></a>

# EXRLoader

A loader for the OpenEXR texture format.

`EXRLoader` currently supports uncompressed, ZIP(S), RLE, PIZ, B44/A and DWA/B compression. Supports reading as UnsignedByte, HalfFloat and Float type data texture.

## Code Example

```js
const loader = new EXRLoader();
const texture = await loader.loadAsync( 'textures/memorial.exr' );
```

<a id="Import"></a>

## Import

EXRLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { EXRLoader } from 'three/addons/loaders/EXRLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new EXRLoader( manager : LoadingManager )

Constructs a new EXR loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="outputFormat"></a>

### .outputFormat : RGBAFormat | RGFormat | RedFormat

Texture output format.

Default is `RGBAFormat`.

<a id="part"></a>

### .part : number

For multi-part EXR files, the index of the part to load.

Default is `0`.

<a id="type"></a>

### .type : HalfFloatType | FloatType

The texture type.

Default is `HalfFloatType`.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( buffer : ArrayBuffer ) : DataTextureLoader~TexData

Parses the given EXR texture data.

**buffer**

The raw texture data.

**Overrides:** [DataTextureLoader#parse](https://threejs.org/docs/pages/DataTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="setDataType"></a>

### .setDataType( value : HalfFloatType | FloatType ) : EXRLoader

Sets the texture type.

**value**

The texture type to set.

**Returns:** A reference to this loader.

<a id="setOutputFormat"></a>

### .setOutputFormat( value : RGBAFormat | RGFormat | RedFormat ) : EXRLoader

Sets texture output format. Defaults to `RGBAFormat`.

**value**

Texture output format.

**Returns:** A reference to this loader.

<a id="setPart"></a>

### .setPart( value : number ) : EXRLoader

For multi-part EXR files, sets which part to load.

**value**

The part index to load.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[examples/jsm/loaders/EXRLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/EXRLoader.js)
