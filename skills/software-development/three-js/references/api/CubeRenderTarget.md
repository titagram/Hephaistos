> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeRenderTarget.html.md) · [API online](https://threejs.org/docs/pages/CubeRenderTarget.html)

*Inheritance: EventDispatcher → RenderTarget →*

<a id="CubeRenderTarget"></a>

# CubeRenderTarget

This class represents a cube render target. It is a special version of `WebGLCubeRenderTarget` which is compatible with `WebGPURenderer`.

<a id="Constructor"></a>

## Constructor

### new CubeRenderTarget( size : number, options : RenderTarget~Options )

Constructs a new cube render target.

**size**

The size of the render target.

Default is `1`.

**options**

The configuration object.

<a id="Properties"></a>

## Properties

<a id="isCubeRenderTarget"></a>

### .isCubeRenderTarget : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="texture"></a>

### .texture : DataArrayTexture

Overwritten with a different texture type.

**Overrides:** [RenderTarget#texture](RenderTarget.md#texture)

<a id="Methods"></a>

## Methods

<a id="clear"></a>

### .clear( renderer : Renderer, color : boolean, depth : boolean, stencil : boolean )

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

### .fromEquirectangularTexture( renderer : Renderer, texture : Texture ) : CubeRenderTarget

Converts the given equirectangular texture to a cube map.

**renderer**

The renderer.

**texture**

The equirectangular texture.

**Returns:** A reference to this cube render target.

<a id="Source"></a>

## Source

[src/renderers/common/CubeRenderTarget.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/CubeRenderTarget.js)
