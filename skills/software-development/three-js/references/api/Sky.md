> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Sky.html.md) · [API online](https://threejs.org/docs/pages/Sky.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="Sky"></a>

# Sky

Represents a skydome for scene backgrounds. Based on [A Practical Analytic Model for Daylight](https://www.researchgate.net/publication/220720443_A_Practical_Analytic_Model_for_Daylight) aka The Preetham Model, the de facto standard for analytical skydomes.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [SkyMesh](SkyMesh.md).

More references:

*   [http://simonwallner.at/project/atmospheric-scattering/](http://simonwallner.at/project/atmospheric-scattering/)
*   [http://blenderartists.org/forum/showthread.php?245954-preethams-sky-impementation-HDR](http://blenderartists.org/forum/showthread.php?245954-preethams-sky-impementation-HDR)

```js
const sky = new Sky();
sky.scale.setScalar( 10000 );
scene.add( sky );
```

It can be useful to hide the sun disc when generating an environment map to avoid artifacts

```js
// disable before rendering environment map
sky.material.uniforms.showSunDisc.value = false;
// ...
// re-enable before scene sky box rendering
sky.material.uniforms.showSunDisc.value = true;
```

<a id="Import"></a>

## Import

Sky is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Sky } from 'three/addons/objects/Sky.js';
```

<a id="Constructor"></a>

## Constructor

### new Sky()

Constructs a new skydome.

<a id="Properties"></a>

## Properties

<a id="isSky"></a>

### .isSky : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[examples/jsm/objects/Sky.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/Sky.js)
