> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGLCubeRenderTarget.html.md) · [API online](https://threejs.org/docs/pages/WebGLCubeRenderTarget.html)

*Inheritance: EventDispatcher → RenderTarget → WebGLRenderTarget →*

<a id="WebGLCubeRenderTarget"></a>

# WebGLCubeRenderTarget

A cube render target used in context of [WebGLRenderer](WebGLRenderer.md).

<a id="Constructor"></a>

## Constructor

### new WebGLCubeRenderTarget( size : number, options : RenderTarget~Options )

Constructs a new cube render target.

**size**

The size of the render target.

Default is `1`.

**options**

The configuration object.

<a id="Properties"></a>

## Properties

<a id="isWebGLCubeRenderTarget"></a>

### .isWebGLCubeRenderTarget : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="texture"></a>

### .texture : DataArrayTexture

Overwritten with a different texture type.

**Overrides:** [WebGLRenderTarget#texture](https://threejs.org/docs/pages/WebGLRenderTarget.html#texture)

<a id="Methods"></a>

## Methods

<a id="clear"></a>

### .clear( renderer : WebGLRenderer, color : boolean, depth : boolean, stencil : boolean )

Clears this cube render target.

**renderer**

The renderer.

**color**

Whether the color buffer should be cleared or not.

Default is `true`.

**depth**

Whether the depth buffer should be cleared or not.

Default is `true`.

**stencil**

Whether the stencil buffer should be cleared or not.

Default is `true`.

<a id="fromEquirectangularTexture"></a>

### .fromEquirectangularTexture( renderer : WebGLRenderer, texture : Texture ) : WebGLCubeRenderTarget

Converts the given equirectangular texture to a cube map.

**renderer**

The renderer.

**texture**

The equirectangular texture.

**Returns:** A reference to this cube render target.

<a id="Source"></a>

## Source

[src/renderers/WebGLCubeRenderTarget.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/WebGLCubeRenderTarget.js)
