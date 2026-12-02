> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SkyMesh.html.md) · [API online](https://threejs.org/docs/pages/SkyMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="SkyMesh"></a>

# SkyMesh

Represents a skydome for scene backgrounds. Based on [A Practical Analytic Model for Daylight](https://www.researchgate.net/publication/220720443_A_Practical_Analytic_Model_for_Daylight) aka The Preetham Model, the de facto standard for analytical skydomes.

Note that this class can only be used with [WebGPURenderer](WebGPURenderer.md). When using [WebGLRenderer](WebGLRenderer.md), use [Sky](Sky.md).

More references:

*   [http://simonwallner.at/project/atmospheric-scattering/](http://simonwallner.at/project/atmospheric-scattering/)
*   [http://blenderartists.org/forum/showthread.php?245954-preethams-sky-impementation-HDR](http://blenderartists.org/forum/showthread.php?245954-preethams-sky-impementation-HDR)

```js
const sky = new SkyMesh();
sky.scale.setScalar( 10000 );
scene.add( sky );
```

It can be useful to hide the sun disc when generating an environment map to avoid artifacts

```js
// disable before rendering environment map
sky.showSunDisc.value = false;
// ...
// re-enable before scene sky box rendering
sky.showSunDisc.value = true;
```

<a id="Import"></a>

## Import

SkyMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SkyMesh } from 'three/addons/objects/SkyMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new SkyMesh()

Constructs a new skydome.

<a id="Properties"></a>

## Properties

<a id="cloudCoverage"></a>

### .cloudCoverage : UniformNode.<float>

The cloud coverage uniform.

<a id="cloudDensity"></a>

### .cloudDensity : UniformNode.<float>

The cloud density uniform.

<a id="cloudElevation"></a>

### .cloudElevation : UniformNode.<float>

The cloud elevation uniform.

<a id="cloudScale"></a>

### .cloudScale : UniformNode.<float>

The cloud scale uniform.

<a id="cloudSpeed"></a>

### .cloudSpeed : UniformNode.<float>

The cloud speed uniform.

<a id="isSky"></a>

### .isSky : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

**Deprecated:** Use isSkyMesh instead.

<a id="isSkyMesh"></a>

### .isSkyMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="mieCoefficient"></a>

### .mieCoefficient : UniformNode.<float>

The strength of Mie scattering by aerosol particles which controls the intensity of the glow around the sun. Higher values produce a brighter glow.

<a id="mieDirectionalG"></a>

### .mieDirectionalG : UniformNode.<float>

The directionality of Mie scattering which controls the size of the glow around the sun. Values closer to `1` produce a smaller and more concentrated halo.

<a id="rayleigh"></a>

### .rayleigh : UniformNode.<float>

The strength of Rayleigh scattering by air molecules which is responsible for the blue color of the sky. Higher values produce a brighter sky.

<a id="showSunDisc"></a>

### .showSunDisc : UniformNode.<float>

Whether to render the solar disc.

<a id="sunPosition"></a>

### .sunPosition : UniformNode.<vec3>

The sun position uniform.

<a id="turbidity"></a>

### .turbidity : UniformNode.<float>

The atmospheric turbidity which controls the amount of haze. Higher values produce a hazier sky.

<a id="Source"></a>

## Source

[examples/jsm/objects/SkyMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/SkyMesh.js)
