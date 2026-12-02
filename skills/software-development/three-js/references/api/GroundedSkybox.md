> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GroundedSkybox.html.md) · [API online](https://threejs.org/docs/pages/GroundedSkybox.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="GroundedSkybox"></a>

# GroundedSkybox

A ground-projected skybox.

By default the object is centered at the camera, so it is often helpful to set `skybox.position.y = height` to put the ground at the origin.

## Code Example

```js
const height = 15, radius = 100;
const skybox = new GroundedSkybox( envMap, height, radius );
skybox.position.y = height;
scene.add( skybox );
```

<a id="Import"></a>

## Import

GroundedSkybox is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GroundedSkybox } from 'three/addons/objects/GroundedSkybox.js';
```

<a id="Constructor"></a>

## Constructor

### new GroundedSkybox( map : Texture, height : number, radius : number, resolution : number )

Constructs a new ground-projected skybox.

**map**

The environment map to use.

**height**

The height is how far the camera that took the photo was above the ground. A larger value will magnify the downward part of the image.

**radius**

The radius of the skybox. Must be large enough to ensure the scene's camera stays inside.

**resolution**

The geometry resolution of the skybox.

Default is `128`.

<a id="Source"></a>

## Source

[examples/jsm/objects/GroundedSkybox.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/GroundedSkybox.js)
