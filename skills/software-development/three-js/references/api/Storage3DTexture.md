> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Storage3DTexture.html.md) · [API online](https://threejs.org/docs/pages/Storage3DTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="Storage3DTexture"></a>

# Storage3DTexture

This special type of texture is intended for compute shaders. It can be used to compute the data of a texture with a compute shader.

Note: This type of texture can only be used with `WebGPURenderer` and a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new Storage3DTexture( width : number, height : number, depth : number )

Constructs a new storage texture.

**width**

The storage texture's width.

Default is `1`.

**height**

The storage texture's height.

Default is `1`.

**depth**

The storage texture's depth.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="image"></a>

### .image : Object

The image object which just represents the texture's dimension.

**Overrides:** [Texture#image](Texture.md#image)

<a id="is3DTexture"></a>

### .is3DTexture : boolean

Indicates whether this texture is a 3D texture.

<a id="isStorageTexture"></a>

### .isStorageTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="magFilter"></a>

### .magFilter : number

The default `magFilter` for storage textures is `THREE.LinearFilter`.

**Overrides:** [Texture#magFilter](Texture.md#magFilter)

<a id="minFilter"></a>

### .minFilter : number

The default `minFilter` for storage textures is `THREE.LinearFilter`.

**Overrides:** [Texture#minFilter](Texture.md#minFilter)

<a id="mipmapsAutoUpdate"></a>

### .mipmapsAutoUpdate : boolean

Whether the renderer regenerates the mipmaps automatically.

Overwritten and set to `false` by default since the WebGPU backend does not support mipmap generation for 3D textures.

Default is `false`.

**Overrides:** [Texture#mipmapsAutoUpdate](Texture.md#mipmapsAutoUpdate)

<a id="wrapR"></a>

### .wrapR : number

This defines how the texture is wrapped in the depth direction and corresponds to _W_ in UVW mapping.

<a id="Methods"></a>

## Methods

<a id="copy"></a>

### .copy( source : Storage3DTexture ) : Storage3DTexture

Copies the values of the given texture to this instance.

**source**

The texture to copy.

**Overrides:** [Texture#copy](Texture.md#copy)

**Returns:** A reference to this instance.

<a id="setSize"></a>

### .setSize( width : number, height : number, depth : number )

Sets the size of the storage 3d texture.

**width**

The new width of the storage texture.

**height**

The new height of the storage texture.

**depth**

The new depth of the storage texture.

<a id="Source"></a>

## Source

[src/renderers/common/Storage3DTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/Storage3DTexture.js)
