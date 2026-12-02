> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FullScreenQuad.html.md) · [API online](https://threejs.org/docs/pages/FullScreenQuad.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="FullScreenQuad"></a>

# FullScreenQuad

This module is a helper for passes which need to render a full screen effect which is quite common in context of post processing.

The intended usage is to reuse a single full screen quad for rendering subsequent passes by just reassigning the `material` reference.

This module can only be used with [WebGLRenderer](WebGLRenderer.md).

<a id="Import"></a>

## Import

FullScreenQuad is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FullScreenQuad } from 'three/addons/postprocessing/Pass.js';
```

<a id="Constructor"></a>

## Constructor

### new FullScreenQuad( material : Material )

Constructs a new full screen quad.

**material**

The material to render te full screen quad with.

<a id="Properties"></a>

## Properties

<a id="material"></a>

### .material : Material

The quad's material.

**Overrides:** [Mesh#material](Mesh.md#material)

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever the instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="render"></a>

### .render( renderer : WebGLRenderer )

Renders the full screen quad.

**renderer**

The renderer.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/Pass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/Pass.js)
