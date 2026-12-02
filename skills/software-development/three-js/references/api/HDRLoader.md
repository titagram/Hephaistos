> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HDRLoader.html.md) · [API online](https://threejs.org/docs/pages/HDRLoader.html)

*Inheritance: Loader → DataTextureLoader →*

<a id="HDRLoader"></a>

# HDRLoader

A loader for the RGBE HDR texture format.

## Code Example

```js
const loader = new HDRLoader();
const envMap = await loader.loadAsync( 'textures/equirectangular/blouberg_sunrise_2_1k.hdr' );
envMap.mapping = THREE.EquirectangularReflectionMapping;
scene.environment = envMap;
```

<a id="Import"></a>

## Import

HDRLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new HDRLoader( manager : LoadingManager )

Constructs a new RGBE/HDR loader.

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

<a id="parse"></a>

### .parse( buffer : ArrayBuffer ) : DataTextureLoader~TexData

Parses the given RGBE texture data.

**buffer**

The raw texture data.

**Overrides:** [DataTextureLoader#parse](https://threejs.org/docs/pages/DataTextureLoader.html#parse)

**Returns:** An object representing the parsed texture data.

<a id="setDataType"></a>

### .setDataType( value : HalfFloatType | FloatType ) : HDRLoader

Sets the texture type.

**value**

The texture type to set.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[examples/jsm/loaders/HDRLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/HDRLoader.js)
