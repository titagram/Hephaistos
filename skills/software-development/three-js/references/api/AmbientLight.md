> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AmbientLight.html.md) · [API online](https://threejs.org/docs/pages/AmbientLight.html)

*Inheritance: EventDispatcher → Object3D → Light →*

<a id="AmbientLight"></a>

# AmbientLight

This light globally illuminates all objects in the scene equally.

It cannot be used to cast shadows as it does not have a direction.

## Code Example

```js
const light = new THREE.AmbientLight( 0x404040 ); // soft white light
scene.add( light );
```

<a id="Constructor"></a>

## Constructor

### new AmbientLight( color : number | Color | string, intensity : number )

Constructs a new ambient light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="isAmbientLight"></a>

### .isAmbientLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/lights/AmbientLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/AmbientLight.js)
