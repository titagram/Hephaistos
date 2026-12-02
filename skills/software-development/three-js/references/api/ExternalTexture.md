> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ExternalTexture.html.md) · [API online](https://threejs.org/docs/pages/ExternalTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="ExternalTexture"></a>

# ExternalTexture

Represents a texture created externally with the same renderer context.

This may be a texture from a protected media stream, device camera feed, or other data feeds like a depth sensor.

<a id="Constructor"></a>

## Constructor

### new ExternalTexture( sourceTexture : WebGLTexture | GPUTexture )

Creates a new raw texture.

**sourceTexture**

The external texture.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isExternalTexture"></a>

### .isExternalTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="sourceTexture"></a>

### .sourceTexture : WebGLTexture | GPUTexture

The external source texture.

Default is `null`.

<a id="Source"></a>

## Source

[src/textures/ExternalTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/ExternalTexture.js)
