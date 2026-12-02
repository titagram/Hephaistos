> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SpotLightHelper.html.md) · [API online](https://threejs.org/docs/pages/SpotLightHelper.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="SpotLightHelper"></a>

# SpotLightHelper

This displays a cone shaped helper object for a [SpotLight](SpotLight.md).

When the spot light or its target are transformed or light properties are changed, it's necessary to call the `update()` method of the respective helper.

## Code Example

```js
const spotLight = new THREE.SpotLight( 0xffffff );
spotLight.position.set( 10, 10, 10 );
scene.add( spotLight );
const spotLightHelper = new THREE.SpotLightHelper( spotLight );
scene.add( spotLightHelper );
```

<a id="Constructor"></a>

## Constructor

### new SpotLightHelper( light : HemisphereLight, color : number | Color | string )

Constructs a new spot light helper.

**light**

The light to be visualized.

**color**

The helper's color. If not set, the helper will take the color of the light.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string

The color parameter passed in the constructor. If not set, the helper will take the color of the light.

<a id="light"></a>

### .light : SpotLight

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

[src/helpers/SpotLightHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/SpotLightHelper.js)
