> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HemisphereLight.html.md) · [API online](https://threejs.org/docs/pages/HemisphereLight.html)

*Inheritance: EventDispatcher → Object3D → Light →*

<a id="HemisphereLight"></a>

# HemisphereLight

A light source positioned directly above the scene, with color fading from the sky color to the ground color.

This light cannot be used to cast shadows.

## Code Example

```js
const light = new THREE.HemisphereLight( 0xffffbb, 0x080820, 1 );
scene.add( light );
```

<a id="Constructor"></a>

## Constructor

### new HemisphereLight( skyColor : number | Color | string, groundColor : number | Color | string, intensity : number )

Constructs a new hemisphere light.

**skyColor**

The light's sky color.

Default is `0xffffff`.

**groundColor**

The light's ground color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="groundColor"></a>

### .groundColor : Color

The light's ground color.

<a id="isHemisphereLight"></a>

### .isHemisphereLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/lights/HemisphereLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/HemisphereLight.js)
