> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PointLightHelper.html.md) · [API online](https://threejs.org/docs/pages/PointLightHelper.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="PointLightHelper"></a>

# PointLightHelper

This displays a helper object consisting of a spherical mesh for visualizing an instance of [PointLight](PointLight.md).

## Code Example

```js
const pointLight = new THREE.PointLight( 0xff0000, 1, 100 );
pointLight.position.set( 10, 10, 10 );
scene.add( pointLight );
const sphereSize = 1;
const pointLightHelper = new THREE.PointLightHelper( pointLight, sphereSize );
scene.add( pointLightHelper );
```

<a id="Constructor"></a>

## Constructor

### new PointLightHelper( light : PointLight, sphereSize : number, color : number | Color | string )

Constructs a new point light helper.

**light**

The light to be visualized.

**sphereSize**

The size of the sphere helper.

Default is `1`.

**color**

The helper's color. If not set, the helper will take the color of the light.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string

The color parameter passed in the constructor. If not set, the helper will take the color of the light.

<a id="light"></a>

### .light : PointLight

The light being visualized.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

### .update()

Updates the helper to match the position of the light being visualized.

<a id="Source"></a>

## Source

[src/helpers/PointLightHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/PointLightHelper.js)
