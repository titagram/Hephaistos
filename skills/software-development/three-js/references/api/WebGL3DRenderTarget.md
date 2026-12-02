> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGL3DRenderTarget.html.md) · [API online](https://threejs.org/docs/pages/WebGL3DRenderTarget.html)

*Inheritance: EventDispatcher → RenderTarget → WebGLRenderTarget →*

<a id="WebGL3DRenderTarget"></a>

# WebGL3DRenderTarget

A 3D render target used in context of [WebGLRenderer](WebGLRenderer.md).

<a id="Constructor"></a>

## Constructor

### new WebGL3DRenderTarget( width : number, height : number, depth : number, options : RenderTarget~Options )

Constructs a new 3D render target.

**width**

The width of the render target.

Default is `1`.

**height**

The height of the render target.

Default is `1`.

**depth**

The height of the render target.

Default is `1`.

**options**

The configuration object.

<a id="Properties"></a>

## Properties

<a id="isWebGL3DRenderTarget"></a>

### .isWebGL3DRenderTarget : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="texture"></a>

### .texture : Data3DTexture

Overwritten with a different texture type.

**Overrides:** [WebGLRenderTarget#texture](https://threejs.org/docs/pages/WebGLRenderTarget.html#texture)

<a id="Source"></a>

## Source

[src/renderers/WebGL3DRenderTarget.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/WebGL3DRenderTarget.js)
