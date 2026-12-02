> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DirectionalLightHelper.html.md) · [API online](https://threejs.org/docs/pages/DirectionalLightHelper.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="DirectionalLightHelper"></a>

# DirectionalLightHelper

Helper object to assist with visualizing a [DirectionalLight](DirectionalLight.md)'s effect on the scene. This consists of a plane and a line representing the light's position and direction.

When the directional light or its target are transformed or light properties are changed, it's necessary to call the `update()` method of the respective helper.

## Code Example

```js
const light = new THREE.DirectionalLight( 0xFFFFFF );
scene.add( light );
const helper = new THREE.DirectionalLightHelper( light, 5 );
scene.add( helper );
```

<a id="Constructor"></a>

## Constructor

### new DirectionalLightHelper( light : DirectionalLight, size : number, color : number | Color | string )

Constructs a new directional light helper.

**light**

The light to be visualized.

**size**

The dimensions of the plane.

Default is `1`.

**color**

The helper's color. If not set, the helper will take the color of the light.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string

The color parameter passed in the constructor. If not set, the helper will take the color of the light.

<a id="light"></a>

### .light : DirectionalLight

The light being visualized.

<a id="lightPlane"></a>

### .lightPlane : Line

Contains the line showing the location of the directional light.

<a id="targetLine"></a>

### .targetLine : Line

Represents the target line of the directional light.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Object3D#dispose](Object3D.md#dispose)

### .update()

Updates the helper to match the position and direction of the light being visualized.

<a id="Source"></a>

## Source

[src/helpers/DirectionalLightHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/DirectionalLightHelper.js)
