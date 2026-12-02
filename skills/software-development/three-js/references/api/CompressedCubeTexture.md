> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CompressedCubeTexture.html.md) · [API online](https://threejs.org/docs/pages/CompressedCubeTexture.html)

*Inheritance: EventDispatcher → Texture → CompressedTexture →*

<a id="CompressedCubeTexture"></a>

# CompressedCubeTexture

Creates a cube texture based on data in compressed form.

These texture are usually loaded with [CompressedTextureLoader](CompressedTextureLoader.md).

<a id="Constructor"></a>

## Constructor

### new CompressedCubeTexture( images : Array.<CompressedTexture>, format : number, type : number )

Constructs a new compressed texture.

**images**

An array of compressed textures.

**format**

The texture format.

Default is `RGBAFormat`.

**type**

The texture type.

Default is `UnsignedByteType`.

<a id="Properties"></a>

## Properties

<a id="isCompressedCubeTexture"></a>

### .isCompressedCubeTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="isCubeTexture"></a>

### .isCubeTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/textures/CompressedCubeTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/CompressedCubeTexture.js)
