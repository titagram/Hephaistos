> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DynamicLightsNode.html.md) · [API online](https://threejs.org/docs/pages/DynamicLightsNode.html)

*Inheritance: EventDispatcher → Node → LightsNode →*

<a id="DynamicLightsNode"></a>

# DynamicLightsNode

A custom version of `LightsNode` that batches supported analytic lights into uniform arrays and loops.

Unsupported lights, node lights, shadow-casting lights, and projected spot lights keep the default per-light path.

<a id="Import"></a>

## Import

DynamicLightsNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DynamicLightsNode } from 'three/addons/tsl/lighting/DynamicLightsNode.js';
```

<a id="Constructor"></a>

## Constructor

### new DynamicLightsNode( options : Object )

Constructs a new dynamic lights node.

**options**

Dynamic lighting configuration.

Default is `{}`.

**maxDirectionalLights**

Maximum number of batched directional lights.

Default is `8`.

**maxPointLights**

Maximum number of batched point lights.

Default is `16`.

**maxSpotLights**

Maximum number of batched spot lights.

Default is `16`.

**maxHemisphereLights**

Maximum number of batched hemisphere lights.

Default is `4`.

<a id="Source"></a>

## Source

[examples/jsm/tsl/lighting/DynamicLightsNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/lighting/DynamicLightsNode.js)
