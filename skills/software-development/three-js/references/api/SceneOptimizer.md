> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SceneOptimizer.html.md) · [API online](https://threejs.org/docs/pages/SceneOptimizer.html)

<a id="SceneOptimizer"></a>

# SceneOptimizer

This class can be used to optimized scenes by converting individual meshes into [BatchedMesh](BatchedMesh.md). This component is an experimental attempt to implement auto-batching in three.js.

<a id="Import"></a>

## Import

SceneOptimizer is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SceneOptimizer } from 'three/addons/utils/SceneOptimizer.js';
```

<a id="Constructor"></a>

## Constructor

### new SceneOptimizer( scene : Scene, options : SceneOptimizer~Options )

Constructs a new scene optimizer.

**scene**

The scene to optimize.

**options**

The configuration options.

<a id="Methods"></a>

## Methods

<a id="disposeMeshes"></a>

### .disposeMeshes( meshesToRemove : Set.<Mesh> )

Removes the given array of meshes from the scene.

**meshesToRemove**

The meshes to remove.

<a id="removeEmptyNodes"></a>

### .removeEmptyNodes( object : Object3D )

Removes empty nodes from all descendants of the given 3D object.

**object**

The 3D object to process.

<a id="toBatchedMesh"></a>

### .toBatchedMesh() : Scene

Performs the auto-baching by identifying groups of meshes in the scene that can be represented as a single [BatchedMesh](BatchedMesh.md). The method modifies the scene by adding instances of `BatchedMesh` and removing the now redundant individual meshes.

**Returns:** The optimized scene.

<a id="toInstancingMesh"></a>

### .toInstancingMesh() : Scene (abstract)

Performs the auto-instancing by identifying groups of meshes in the scene that can be represented as a single [InstancedMesh](InstancedMesh.md). The method modifies the scene by adding instances of `InstancedMesh` and removing the now redundant individual meshes.

This method is not yet implemented.

**Returns:** The optimized scene.

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `SceneOptimizer`.

**debug**  
boolean

Whether to enable debug mode or not.

Default is `false`.

<a id="Source"></a>

## Source

[examples/jsm/utils/SceneOptimizer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/SceneOptimizer.js)
