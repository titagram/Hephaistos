> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightProbeGridHelperWebGL.html.md) · [API online](https://threejs.org/docs/pages/LightProbeGridHelperWebGL.html)

*Inheritance: EventDispatcher → Object3D → Mesh → InstancedMesh →*

<a id="LightProbeGridHelperWebGL"></a>

# LightProbeGridHelperWebGL

Visualizes an [LightProbeGridWebGL](LightProbeGridWebGL.md) by rendering a sphere at each probe position, shaded with the probe's L2 spherical harmonics.

Uses a single `InstancedMesh` draw call for all probes.

## Code Example

```js
const helper = new LightProbeGridHelperWebGL( probes );
scene.add( helper );
```

<a id="Import"></a>

## Import

LightProbeGridHelperWebGL is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LightProbeGridHelperWebGL } from 'three/addons/helpers/LightProbeGridHelperWebGL.js';
```

<a id="Constructor"></a>

## Constructor

### new LightProbeGridHelperWebGL( probes : LightProbeGridWebGL, sphereSize : number )

Constructs a new irradiance probe grid helper.

**probes**

The probe grid to visualize.

**sphereSize**

The radius of each probe sphere.

Default is `0.12`.

<a id="Properties"></a>

## Properties

<a id="probes"></a>

### .probes : LightProbeGridWebGL

The probe grid to visualize.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [InstancedMesh#dispose](InstancedMesh.md#dispose)

### .update()

Rebuilds instance matrices and UVW attributes from the current probe grid. Call this after changing `probes` or after re-baking.

<a id="Source"></a>

## Source

[examples/jsm/helpers/LightProbeGridHelperWebGL.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/LightProbeGridHelperWebGL.js)
