> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SunLight.html.md) · [API online](https://threejs.org/docs/pages/SunLight.html)

*Inheritance: EventDispatcher → Object3D → Light →*

<a id="SunLight"></a>

# SunLight

A sun-like light that gets emitted in a specific direction, with rays that are all parallel, and casts Cascaded Shadow Maps (CSM) via [SunLightShadow](SunLightShadow.md), suited for lighting large scenes.

Please be aware that `SunLight` is not a good fit for small, bounded scenes like dioramas, single rooms or model-viewers. Small scenes don't benefit from CSM because most content will be located in the last shadow cascade with the lowest shadow map resolution.

Unlike [DirectionalLight](DirectionalLight.md), the light has no target: like [HemisphereLight](HemisphereLight.md), its direction is defined by its position. The light shines from its position towards the origin and points straight down by default.

```js
const sun = new SunLight( 0xfff2e3, 3 );
sun.position.set( 1, 1, 1 );
sun.castShadow = true;
scene.add( sun );
```

When used with `WebGPURenderer`, the light must be assigned its node implementation first:

```js
SunLight.registerNode( SunLightNode );
```

<a id="Import"></a>

## Import

SunLight is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SunLight } from 'three/addons/lights/SunLight.js';
```

<a id="Constructor"></a>

## Constructor

### new SunLight( color : number | Color | string, intensity : number )

Constructs a new sun light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="isSunLight"></a>

### .isSunLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="shadow"></a>

### .shadow : SunLightShadow

This property holds the light's shadow configuration.

<a id="Source"></a>

## Source

[examples/jsm/lights/SunLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/SunLight.js)
