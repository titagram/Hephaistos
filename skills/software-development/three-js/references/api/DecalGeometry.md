> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DecalGeometry.html.md) · [API online](https://threejs.org/docs/pages/DecalGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="DecalGeometry"></a>

# DecalGeometry

This class can be used to create a decal mesh that serves different kinds of purposes e.g. adding unique details to models, performing dynamic visual environmental changes or covering seams.

Please not that decal projections can be distorted when used around corners. More information at this GitHub issue: [Decal projections without distortions](https://github.com/mrdoob/three.js/issues/21187).

Reference: [How to project decals](http://blog.wolfire.com/2009/06/how-to-project-decals/)

## Code Example

```js
const geometry = new DecalGeometry( mesh, position, orientation, size );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
```

<a id="Import"></a>

## Import

DecalGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DecalGeometry } from 'three/addons/geometries/DecalGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new DecalGeometry( mesh : Mesh, position : Vector3, orientation : Euler, size : Vector3 )

Constructs a new decal geometry.

**mesh**

The base mesh the decal should be projected on.

**position**

The position of the decal projector.

**orientation**

The orientation of the decal projector.

**size**

The scale of the decal projector.

<a id="Source"></a>

## Source

[examples/jsm/geometries/DecalGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/DecalGeometry.js)
