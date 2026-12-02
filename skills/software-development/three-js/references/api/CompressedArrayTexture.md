> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CompressedArrayTexture.html.md) · [API online](https://threejs.org/docs/pages/CompressedArrayTexture.html)

*Inheritance: EventDispatcher → Texture → CompressedTexture →*

<a id="CompressedArrayTexture"></a>

# CompressedArrayTexture

Creates a texture 2D array based on data in compressed form.

These texture are usually loaded with [CompressedTextureLoader](CompressedTextureLoader.md).

<a id="Constructor"></a>

## Constructor

### new CompressedArrayTexture( mipmaps : Array.<Object>, width : number, height : number, depth : number, format : number, type : number )

Constructs a new compressed array texture.

**mipmaps**

This array holds for all mipmaps (including the bases mip) the data and dimensions.

**width**

The width of the texture.

**height**

The height of the texture.

**depth**

The depth of the texture.

**format**

The min filter value.

Default is `RGBAFormat`.

**type**

The min filter value.

Default is `UnsignedByteType`.

<a id="Properties"></a>

## Properties

<a id="image"></a>

### .image : Object

The image property of a compressed texture just defines its dimensions.

**Overrides:** [CompressedTexture#image](CompressedTexture.md#image)

<a id="isCompressedArrayTexture"></a>

### .isCompressedArrayTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="layerUpdates"></a>

### .layerUpdates : Set.<number>

A set of all layers which need to be updated in the texture.

<a id="wrapR"></a>

### .wrapR : RepeatWrapping | ClampToEdgeWrapping | MirroredRepeatWrapping

This defines how the texture is wrapped in the depth and corresponds to _W_ in UVW mapping.

Default is `ClampToEdgeWrapping`.

<a id="Methods"></a>

## Methods

<a id="addLayerUpdate"></a>

### .addLayerUpdate( layerIndex : number )

Describes that a specific layer of the texture needs to be updated. Normally when [Texture#needsUpdate](Texture.md#needsUpdate) is set to `true`, the entire compressed texture array is sent to the GPU. Marking specific layers will only transmit subsets of all mipmaps associated with a specific depth in the array which is often much more performant.

**layerIndex**

The layer index that should be updated.

<a id="clearLayerUpdates"></a>

### .clearLayerUpdates()

Resets the layer updates registry.

<a id="copy"></a>

### .copy( source : CompressedArrayTexture ) : CompressedArrayTexture

Copies the values of the given texture to this instance.

**source**

The texture to copy.

**Overrides:** [CompressedTexture#copy](https://threejs.org/docs/pages/CompressedTexture.html#copy)

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/textures/CompressedArrayTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/CompressedArrayTexture.js)
