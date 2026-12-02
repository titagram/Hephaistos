> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGLArrayRenderTarget.html.md) · [API online](https://threejs.org/docs/pages/WebGLArrayRenderTarget.html)

*Inheritance: EventDispatcher → RenderTarget → WebGLRenderTarget →*

<a id="WebGLArrayRenderTarget"></a>

# WebGLArrayRenderTarget

An array render target used in context of [WebGLRenderer](WebGLRenderer.md).

<a id="Constructor"></a>

## Constructor

### new WebGLArrayRenderTarget( width : number, height : number, depth : number, options : RenderTarget~Options )

Constructs a new array render target.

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

<a id="isWebGLArrayRenderTarget"></a>

### .isWebGLArrayRenderTarget : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="texture"></a>

### .texture : DataArrayTexture

Overwritten with a different texture type.

**Overrides:** [WebGLRenderTarget#texture](https://threejs.org/docs/pages/WebGLRenderTarget.html#texture)

<a id="Source"></a>

## Source

[src/renderers/WebGLArrayRenderTarget.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/WebGLArrayRenderTarget.js)
