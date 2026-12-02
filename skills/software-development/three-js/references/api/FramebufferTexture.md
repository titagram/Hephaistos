> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FramebufferTexture.html.md) · [API online](https://threejs.org/docs/pages/FramebufferTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="FramebufferTexture"></a>

# FramebufferTexture

This class can only be used in combination with `copyFramebufferToTexture()` methods of renderers. It extracts the contents of the current bound framebuffer and provides it as a texture for further usage.

## Code Example

```js
const pixelRatio = window.devicePixelRatio;
const textureSize = 128 * pixelRatio;
const frameTexture = new FramebufferTexture( textureSize, textureSize );
// calculate start position for copying part of the frame data
const vector = new Vector2();
vector.x = ( window.innerWidth * pixelRatio / 2 ) - ( textureSize / 2 );
vector.y = ( window.innerHeight * pixelRatio / 2 ) - ( textureSize / 2 );
renderer.render( scene, camera );
// copy part of the rendered frame into the framebuffer texture
renderer.copyFramebufferToTexture( frameTexture, vector );
```

<a id="Constructor"></a>

## Constructor

### new FramebufferTexture( width : number, height : number )

Constructs a new framebuffer texture.

**width**

The width of the texture.

**height**

The height of the texture.

<a id="Properties"></a>

## Properties

<a id="generateMipmaps"></a>

### .generateMipmaps : boolean

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to `false` by default.

Default is `false`.

**Overrides:** [Texture#generateMipmaps](Texture.md#generateMipmaps)

<a id="isFramebufferTexture"></a>

### .isFramebufferTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="magFilter"></a>

### .magFilter : NearestFilter | NearestMipmapNearestFilter | NearestMipmapLinearFilter | LinearFilter | LinearMipmapNearestFilter | LinearMipmapLinearFilter

How the texture is sampled when a texel covers more than one pixel.

Overwritten and set to `NearestFilter` by default to disable filtering.

Default is `NearestFilter`.

**Overrides:** [Texture#magFilter](Texture.md#magFilter)

<a id="minFilter"></a>

### .minFilter : NearestFilter | NearestMipmapNearestFilter | NearestMipmapLinearFilter | LinearFilter | LinearMipmapNearestFilter | LinearMipmapLinearFilter

How the texture is sampled when a texel covers less than one pixel.

Overwritten and set to `NearestFilter` by default to disable filtering.

Default is `NearestFilter`.

**Overrides:** [Texture#minFilter](Texture.md#minFilter)

<a id="Source"></a>

## Source

[src/textures/FramebufferTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/FramebufferTexture.js)
