> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Data3DTexture.html.md) · [API online](https://threejs.org/docs/pages/Data3DTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="Data3DTexture"></a>

# Data3DTexture

Creates a three-dimensional texture from raw data, with parameters to divide it into width, height, and depth.

<a id="Constructor"></a>

## Constructor

### new Data3DTexture( data : TypedArray, width : number, height : number, depth : number )

Constructs a new data array texture.

**data**

The buffer data.

Default is `null`.

**width**

The width of the texture.

Default is `1`.

**height**

The height of the texture.

Default is `1`.

**depth**

The depth of the texture.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="flipY"></a>

### .flipY : boolean

If set to `true`, the texture is flipped along the vertical axis when uploaded to the GPU.

Overwritten and set to `false` by default.

Default is `false`.

**Overrides:** [Texture#flipY](Texture.md#flipY)

<a id="generateMipmaps"></a>

### .generateMipmaps : boolean

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to `false` by default.

Default is `false`.

**Overrides:** [Texture#generateMipmaps](Texture.md#generateMipmaps)

<a id="image"></a>

### .image : Object

The image definition of a data texture.

**Overrides:** [Texture#image](Texture.md#image)

<a id="isData3DTexture"></a>

### .isData3DTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="magFilter"></a>

### .magFilter : NearestFilter | NearestMipmapNearestFilter | NearestMipmapLinearFilter | LinearFilter | LinearMipmapNearestFilter | LinearMipmapLinearFilter

How the texture is sampled when a texel covers more than one pixel.

Overwritten and set to `NearestFilter` by default.

Default is `NearestFilter`.

**Overrides:** [Texture#magFilter](Texture.md#magFilter)

<a id="minFilter"></a>

### .minFilter : NearestFilter | NearestMipmapNearestFilter | NearestMipmapLinearFilter | LinearFilter | LinearMipmapNearestFilter | LinearMipmapLinearFilter

How the texture is sampled when a texel covers less than one pixel.

Overwritten and set to `NearestFilter` by default.

Default is `NearestFilter`.

**Overrides:** [Texture#minFilter](Texture.md#minFilter)

<a id="unpackAlignment"></a>

### .unpackAlignment : boolean

Specifies the alignment requirements for the start of each pixel row in memory.

Overwritten and set to `1` by default.

Default is `1`.

**Overrides:** [Texture#unpackAlignment](Texture.md#unpackAlignment)

<a id="wrapR"></a>

### .wrapR : RepeatWrapping | ClampToEdgeWrapping | MirroredRepeatWrapping

This defines how the texture is wrapped in the depth and corresponds to _W_ in UVW mapping.

Default is `ClampToEdgeWrapping`.

<a id="Methods"></a>

## Methods

<a id="copy"></a>

### .copy( source : Data3DTexture ) : Data3DTexture

Copies the values of the given texture to this instance.

**source**

The texture to copy.

**Overrides:** [Texture#copy](Texture.md#copy)

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/textures/Data3DTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/Data3DTexture.js)
