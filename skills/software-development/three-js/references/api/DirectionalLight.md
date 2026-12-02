> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DirectionalLight.html.md) · [API online](https://threejs.org/docs/pages/DirectionalLight.html)

*Inheritance: EventDispatcher → Object3D → Light →*

<a id="DirectionalLight"></a>

# DirectionalLight

A light that gets emitted in a specific direction. This light will behave as though it is infinitely far away and the rays produced from it are all parallel. The common use case for this is to simulate daylight; the sun is far enough away that its position can be considered to be infinite, and all light rays coming from it are parallel.

A common point of confusion for directional lights is that setting the rotation has no effect. This is because three.js's DirectionalLight is the equivalent to what is often called a 'Target Direct Light' in other applications.

This means that its direction is calculated as pointing from the light's [Object3D#position](Object3D.md#position) to the [DirectionalLight#target](#target) position (as opposed to a 'Free Direct Light' that just has a rotation component).

This light can cast shadows - see the [DirectionalLightShadow](DirectionalLightShadow.md) for details.

## Code Example

```js
// White directional light at half intensity shining from the top.
const directionalLight = new THREE.DirectionalLight( 0xffffff, 0.5 );
scene.add( directionalLight );
```

<a id="Constructor"></a>

## Constructor

### new DirectionalLight( color : number | Color | string, intensity : number )

Constructs a new directional light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="isDirectionalLight"></a>

### .isDirectionalLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="shadow"></a>

### .shadow : DirectionalLightShadow

This property holds the light's shadow configuration.

<a id="target"></a>

### .target : Object3D

The directional light points from its position to the target's position.

For the target's position to be changed to anything other than the default, it must be added to the scene.

It is also possible to set the target to be another 3D object in the scene. The light will now track the target object.

<a id="Source"></a>

## Source

[src/lights/DirectionalLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/DirectionalLight.js)
