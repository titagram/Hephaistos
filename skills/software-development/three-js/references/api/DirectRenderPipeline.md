> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DirectRenderPipeline.html.md) · [API online](https://threejs.org/docs/pages/DirectRenderPipeline.html)

*Inheritance: RenderPipeline →*

<a id="DirectRenderPipeline"></a>

# DirectRenderPipeline

An alternative render pipeline that applies output processing directly in material shaders. This avoids the intermediate framebuffer and output pass used by [Renderer](Renderer.md), but changes blending and is not compatible with materials that sample the framebuffer, such as transmissive materials. With the WebGL backend, `antialias` has no effect.

Note: This module can only be used with `WebGPURenderer`.

## Code Example

```js
const renderPipeline = new DirectRenderPipeline( renderer );
renderPipeline.render( scene, camera );
```

<a id="Constructor"></a>

## Constructor

### new DirectRenderPipeline( renderer : Renderer, outputNode : Node.<vec4> )

Constructs a direct render pipeline.

**renderer**

A reference to the renderer.

**outputNode**

An optional output node.

<a id="Properties"></a>

## Properties

<a id="isDirectRenderPipeline"></a>

### .isDirectRenderPipeline : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

Renders the scene with output processing applied directly in material shaders.

**scene**

The scene or object to render.

**camera**

The camera.

**Overrides:** [RenderPipeline#render](RenderPipeline.md#render)

<a id="Source"></a>

## Source

[src/renderers/common/DirectRenderPipeline.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/DirectRenderPipeline.js)
