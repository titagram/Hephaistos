> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PlaneHelper.html.md) · [API online](https://threejs.org/docs/pages/PlaneHelper.html)

*Inheritance: EventDispatcher → Object3D → Line →*

<a id="PlaneHelper"></a>

# PlaneHelper

A helper object to visualize an instance of [Plane](Plane.md).

## Code Example

```js
const plane = new THREE.Plane( new THREE.Vector3( 1, 1, 0.2 ), 3 );
const helper = new THREE.PlaneHelper( plane, 1, 0xffff00 );
scene.add( helper );
```

<a id="Constructor"></a>

## Constructor

### new PlaneHelper( plane : Plane, size : number, hex : number | Color | string )

Constructs a new plane helper.

**plane**

The plane to be visualized.

**size**

The side length of plane helper.

Default is `1`.

**hex**

The helper's color.

Default is `0xffff00`.

<a id="Properties"></a>

## Properties

<a id="plane"></a>

### .plane : Plane

The plane being visualized.

<a id="size"></a>

### .size : number

The side length of plane helper.

Default is `1`.

<a id="Methods"></a>

## Methods

### .dispose()

Updates the helper to match the position and direction of the light being visualized.

**Overrides:** [Line#dispose](https://threejs.org/docs/pages/Line.html#dispose)

<a id="Source"></a>

## Source

[src/helpers/PlaneHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/PlaneHelper.js)
