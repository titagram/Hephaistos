> Three.js r187 · Addons / Physics · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AmmoPhysics.html.md) · [API online](https://threejs.org/docs/pages/AmmoPhysics.html)

<a id="AmmoPhysics"></a>

# AmmoPhysics

Can be used to include Ammo.js as a Physics engine into `three.js` apps. The API can be initialized via:

The component automatically imports Ammo.js from a CDN so make sure to use the component with an active Internet connection.

## Code Example

```js
const physics = await AmmoPhysics();
```

<a id="Import"></a>

## Import

AmmoPhysics is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { AmmoPhysics } from 'three/addons/physics/AmmoPhysics.js';
```

<a id="Methods"></a>

## Methods

<a id="addMesh"></a>

### .addMesh( mesh : Mesh, mass : number, restitution : number )

Adds the given mesh to this physics simulation.

**mesh**

The mesh to add.

**mass**

The mass in kg of the mesh.

Default is `0`.

**restitution**

The restitution of the mesh, usually from 0 to 1. Represents how "bouncy" objects are when they collide with each other.

Default is `0`.

<a id="addScene"></a>

### .addScene( scene : Object3D )

Adds the given scene to this physics simulation. Only meshes with a `physics` object in their [Object3D#userData](Object3D.md#userData) field will be honored. The object can be used to store the mass of the mesh. E.g.:

```js
box.userData.physics = { mass: 1 };
```

**scene**

The scene or any type of 3D object to add.

<a id="setMeshPosition"></a>

### .setMeshPosition( mesh : Mesh, position : Vector3, index : number )

Set the position of the given mesh which is part of the physics simulation. Calling this method will reset the current simulated velocity of the mesh.

**mesh**

The mesh to update the position for.

**position**

The new position.

**index**

If the mesh is instanced, the index represents the instanced ID.

Default is `0`.

<a id="Source"></a>

## Source

[examples/jsm/physics/AmmoPhysics.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/physics/AmmoPhysics.js)
