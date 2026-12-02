> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VideoTexture.html.md) · [API online](https://threejs.org/docs/pages/VideoTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="VideoTexture"></a>

# VideoTexture

A texture for use with a video.

Note: When using video textures with [WebGPURenderer](WebGPURenderer.md), [Texture#colorSpace](Texture.md#colorSpace) must be set to THREE.SRGBColorSpace.

Note: After the initial use of a texture, its dimensions, format, and type cannot be changed. Instead, call [Texture#dispose](Texture.md#dispose) on the texture and instantiate a new one.

## Code Example

```js
// assuming you have created a HTML video element with id="video"
const video = document.getElementById( 'video' );
const texture = new THREE.VideoTexture( video );
```

<a id="Constructor"></a>

## Constructor

### new VideoTexture( video : HTMLVideoElement, mapping : number, wrapS : number, wrapT : number, magFilter : number, minFilter : number, format : number, type : number, anisotropy : number )

Constructs a new video texture.

**video**

The video element to use as a data source for the texture.

**mapping**

The texture mapping.

Default is `Texture.DEFAULT_MAPPING`.

**wrapS**

The wrapS value.

Default is `ClampToEdgeWrapping`.

**wrapT**

The wrapT value.

Default is `ClampToEdgeWrapping`.

**magFilter**

The mag filter value.

Default is `LinearFilter`.

**minFilter**

The min filter value.

Default is `LinearFilter`.

**format**

The texture format.

Default is `RGBAFormat`.

**type**

The texture type.

Default is `UnsignedByteType`.

**anisotropy**

The anisotropy value.

Default is `Texture.DEFAULT_ANISOTROPY`.

<a id="Properties"></a>

## Properties

<a id="generateMipmaps"></a>

### .generateMipmaps : boolean

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to `false` by default.

Default is `false`.

**Overrides:** [Texture#generateMipmaps](Texture.md#generateMipmaps)

<a id="isVideoTexture"></a>

### .isVideoTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

### .update()

This method is called automatically by the renderer and sets [Texture#needsUpdate](Texture.md#needsUpdate) to `true` every time a new frame is available.

Only relevant if `requestVideoFrameCallback` is not supported in the browser.

<a id="Source"></a>

## Source

[src/textures/VideoTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/VideoTexture.js)
