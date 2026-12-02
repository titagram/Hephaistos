> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightProbeHelper.html.md) · [API online](https://threejs.org/docs/pages/LightProbeHelper.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="LightProbeHelper"></a>

# LightProbeHelper

Renders a sphere to visualize a light probe in the scene.

This helper can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import from `LightProbeHelperGPU.js`.

## Code Example

```js
const helper = new LightProbeHelper( lightProbe );
scene.add( helper );
```

<a id="Import"></a>

## Import

LightProbeHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LightProbeHelper } from 'three/addons/helpers/LightProbeHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new LightProbeHelper( lightProbe : LightProbe, size : number )

Constructs a new light probe helper.

**lightProbe**

The light probe to visualize.

**size**

The size of the helper.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="lightProbe"></a>

### .lightProbe : LightProbe

The light probe to visualize.

<a id="size"></a>

### .size : number

The size of the helper.

Default is `1`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/helpers/LightProbeHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/LightProbeHelper.js)
