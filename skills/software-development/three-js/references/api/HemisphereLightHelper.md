> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HemisphereLightHelper.html.md) · [API online](https://threejs.org/docs/pages/HemisphereLightHelper.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="HemisphereLightHelper"></a>

# HemisphereLightHelper

Creates a visual aid consisting of a spherical mesh for a given [HemisphereLight](HemisphereLight.md).

When the hemisphere light is transformed or its light properties are changed, it's necessary to call the `update()` method of the respective helper.

## Code Example

```js
const light = new THREE.HemisphereLight( 0xffffbb, 0x080820, 1 );
const helper = new THREE.HemisphereLightHelper( light, 5 );
scene.add( helper );
```

<a id="Constructor"></a>

## Constructor

### new HemisphereLightHelper( light : HemisphereLight, size : number, color : number | Color | string )

Constructs a new hemisphere light helper.

**light**

The light to be visualized.

**size**

The size of the mesh used to visualize the light.

Default is `1`.

**color**

The helper's color. If not set, the helper will take the color of the light.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string

The color parameter passed in the constructor. If not set, the helper will take the color of the light.

<a id="light"></a>

### .light : HemisphereLight

The light being visualized.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Object3D#dispose](Object3D.md#dispose)

### .update()

Updates the helper to match the position and direction of the light being visualized.

<a id="Source"></a>

## Source

[src/helpers/HemisphereLightHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/HemisphereLightHelper.js)
