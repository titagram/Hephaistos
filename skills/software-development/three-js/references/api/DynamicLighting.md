> Three.js r187 · Addons / Lighting · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DynamicLighting.html.md) · [API online](https://threejs.org/docs/pages/DynamicLighting.html)

*Inheritance: Lighting →*

<a id="DynamicLighting"></a>

# DynamicLighting

A custom lighting implementation that batches supported analytic lights into uniform arrays so light count changes do not recompile materials.

## Code Example

```js
const lighting = new DynamicLighting( { maxPointLights: 64 } );
renderer.lighting = lighting;
```

<a id="Import"></a>

## Import

DynamicLighting is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DynamicLighting } from 'three/addons/lighting/DynamicLighting.js';
```

<a id="Constructor"></a>

## Constructor

### new DynamicLighting( options : Object )

Constructs a new dynamic lighting system.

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

<a id="Classes"></a>

## Classes

[DynamicLighting](DynamicLighting.md)

<a id="Methods"></a>

## Methods

<a id="createNode"></a>

### .createNode( lights : Array.<Light> ) : DynamicLightsNode

Creates a new dynamic lights node for the given array of lights.

**lights**

The lights to bind to the node.

**Overrides:** [Lighting#createNode](https://threejs.org/docs/pages/Lighting.html#createNode)

**Returns:** The dynamic lights node.

<a id="getNode"></a>

### .getNode( scene : Scene ) : LightsNode

Returns a lights node for the given scene.

**scene**

The scene.

**Overrides:** [Lighting#getNode](https://threejs.org/docs/pages/Lighting.html#getNode)

**Returns:** The lights node.

<a id="Source"></a>

## Source

[examples/jsm/lighting/DynamicLighting.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lighting/DynamicLighting.js)
