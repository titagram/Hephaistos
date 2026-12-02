> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TextureHelper.html.md) · [API online](https://threejs.org/docs/pages/TextureHelper.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="TextureHelper"></a>

# TextureHelper

A helper that can be used to display any type of texture for debugging purposes. Depending on the type of texture (2D, 3D, Array), the helper becomes a plane or box mesh.

This helper can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import from `TextureHelperGPU.js`.

<a id="Import"></a>

## Import

TextureHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TextureHelper } from 'three/addons/helpers/TextureHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new TextureHelper( texture : Texture, width : number, height : number, depth : number )

Constructs a new texture helper.

**texture**

The texture to visualize.

**width**

The helper's width.

Default is `1`.

**height**

The helper's height.

Default is `1`.

**depth**

The helper's depth.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="texture"></a>

### .texture : Texture

The texture to visualize.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/helpers/TextureHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/TextureHelper.js)
