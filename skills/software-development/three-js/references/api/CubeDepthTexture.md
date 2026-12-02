> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeDepthTexture.html.md) · [API online](https://threejs.org/docs/pages/CubeDepthTexture.html)

*Inheritance: EventDispatcher → Texture → DepthTexture →*

<a id="CubeDepthTexture"></a>

# CubeDepthTexture

This class can be used to automatically save the depth information of a cube rendering into a cube texture with depth format. Used for PointLight shadows.

<a id="Constructor"></a>

## Constructor

### new CubeDepthTexture( size : number, type : number, mapping : number, wrapS : number, wrapT : number, magFilter : number, minFilter : number, anisotropy : number, format : number )

Constructs a new cube depth texture.

**size**

The size (width and height) of each cube face.

**type**

The texture type.

Default is `UnsignedIntType`.

**mapping**

The texture mapping.

Default is `CubeReflectionMapping`.

**wrapS**

The wrapS value.

Default is `ClampToEdgeWrapping`.

**wrapT**

The wrapT value.

Default is `ClampToEdgeWrapping`.

**magFilter**

The mag filter value.

Default is `NearestFilter`.

**minFilter**

The min filter value.

Default is `NearestFilter`.

**anisotropy**

The anisotropy value.

Default is `Texture.DEFAULT_ANISOTROPY`.

**format**

The texture format.

Default is `DepthFormat`.

<a id="Properties"></a>

## Properties

<a id="images"></a>

### .images : Array.<Image>

Alias for [CubeDepthTexture#image](https://threejs.org/docs/pages/CubeDepthTexture.html#image).

<a id="isCubeDepthTexture"></a>

### .isCubeDepthTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="isCubeTexture"></a>

### .isCubeTexture : boolean (readonly)

Set to true for cube texture handling in WebGLTextures.

Default is `true`.

<a id="Source"></a>

## Source

[src/textures/CubeDepthTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/CubeDepthTexture.js)
