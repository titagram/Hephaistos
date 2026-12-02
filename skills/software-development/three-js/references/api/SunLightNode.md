> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SunLightNode.html.md) · [API online](https://threejs.org/docs/pages/SunLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="SunLightNode"></a>

# SunLightNode

Module for representing sun lights as nodes. Register it with [SunLight](SunLight.md) to use the light with `WebGPURenderer`:

## Code Example

```js
SunLight.registerNode( SunLightNode );
```

<a id="Import"></a>

## Import

SunLightNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SunLightNode } from 'three/addons/lights/SunLightNode.js';
```

<a id="Constructor"></a>

## Constructor

### new SunLightNode( light : SunLight )

Constructs a new sun light node.

**light**

The sun light source.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setupShadowNode"></a>

### .setupShadowNode() : SunShadowNode

Overwritten to setup the cascaded shadows of sun lights.

**Overrides:** [AnalyticLightNode#setupShadowNode](AnalyticLightNode.md#setupShadowNode)

**Returns:** The created shadow node.

<a id="Source"></a>

## Source

[examples/jsm/lights/SunLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/SunLightNode.js)
