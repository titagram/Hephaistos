> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RectAreaLightHelper.html.md) · [API online](https://threejs.org/docs/pages/RectAreaLightHelper.html)

*Inheritance: EventDispatcher → Object3D → Line →*

<a id="RectAreaLightHelper"></a>

# RectAreaLightHelper

Creates a visual aid for rect area lights.

`RectAreaLightHelper` must be added as a child of the light.

## Code Example

```js
const light = new THREE.RectAreaLight( 0xffffbb, 1.0, 5, 5 );
const helper = new RectAreaLightHelper( light );
light.add( helper );
```

<a id="Import"></a>

## Import

RectAreaLightHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RectAreaLightHelper } from 'three/addons/helpers/RectAreaLightHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new RectAreaLightHelper( light : RectAreaLight, color : number | Color | string )

Constructs a new rect area light helper.

**light**

The light to visualize.

**color**

The helper's color. If this is not the set, the helper will take the color of the light.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string | undefined

The helper's color. If `undefined`, the helper will take the color of the light.

<a id="light"></a>

### .light : RectAreaLight

The light to visualize.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Line#dispose](https://threejs.org/docs/pages/Line.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/helpers/RectAreaLightHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/RectAreaLightHelper.js)
