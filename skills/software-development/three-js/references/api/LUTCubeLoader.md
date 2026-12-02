> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LUTCubeLoader.html.md) · [API online](https://threejs.org/docs/pages/LUTCubeLoader.html)

*Inheritance: Loader →*

<a id="LUTCubeLoader"></a>

# LUTCubeLoader

A loader for the Cube LUT format.

References:

*   [Cube LUT Specification](https://web.archive.org/web/20220220033515/https://wwwimages2.adobe.com/content/dam/acom/en/products/speedgrade/cc/pdfs/cube-lut-specification-1.0.pdf)

## Code Example

```js
const loader = new LUTCubeLoader();
const map = loader.loadAsync( 'luts/Bourbon 64.CUBE' );
```

<a id="Import"></a>

## Import

LUTCubeLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LUTCubeLoader } from 'three/addons/loaders/LUTCubeLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new LUTCubeLoader( manager : LoadingManager )

Constructs a new Cube LUT loader.

**manager**

The loading manager.

<a id="Classes"></a>

## Classes

[LUTCubeLoader](LUTCubeLoader.md)

<a id="Properties"></a>

## Properties

<a id="type"></a>

### .type : UnsignedByteType | FloatType

The texture type.

Default is `UnsignedByteType`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded Cube LUT asset to the `onLoad()` callback.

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

### .parse( input : string ) : Object

Parses the given Cube LUT data and returns the resulting 3D data texture.

**input**

The raw Cube LUT data as a string.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed Cube LUT.

<a id="setType"></a>

### .setType( type : UnsignedByteType | FloatType ) : LUTCubeLoader

Sets the texture type.

**type**

The texture type to set.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[examples/jsm/loaders/LUTCubeLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/LUTCubeLoader.js)
