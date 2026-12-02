> Three.js r187 · Addons / Interactive · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SelectionBox.html.md) · [API online](https://threejs.org/docs/pages/SelectionBox.html)

<a id="SelectionBox"></a>

# SelectionBox

This class can be used to select 3D objects in a scene with a selection box. It is recommended to visualize the selected area with the help of [SelectionHelper](SelectionHelper.md).

## Code Example

```js
const selectionBox = new SelectionBox( camera, scene );
const selectedObjects = selectionBox.select( startPoint, endPoint );
```

<a id="Import"></a>

## Import

SelectionBox is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SelectionBox } from 'three/addons/interactive/SelectionBox.js';
```

<a id="Constructor"></a>

## Constructor

### new SelectionBox( camera : Camera, scene : Scene, deep : number )

Constructs a new selection box.

**camera**

The camera the scene is rendered with.

**scene**

The scene.

**deep**

How deep the selection frustum of perspective cameras should extend.

Default is `Number.MAX_VALUE`.

<a id="Properties"></a>

## Properties

<a id="batches"></a>

### .batches : Object

The selected batches of batched meshes.

<a id="camera"></a>

### .camera : Camera

The camera the scene is rendered with.

<a id="collection"></a>

### .collection : Array.<Object3D>

The selected 3D objects.

<a id="deep"></a>

### .deep : number

How deep the selection frustum of perspective cameras should extend.

Default is `Number.MAX_VALUE`.

<a id="endPoint"></a>

### .endPoint : Vector3

The end point of the selection.

<a id="instances"></a>

### .instances : Object

The selected instance IDs of instanced meshes.

<a id="scene"></a>

### .scene : Scene

The camera the scene is rendered with.

<a id="startPoint"></a>

### .startPoint : Vector3

The start point of the selection.

<a id="Methods"></a>

## Methods

<a id="select"></a>

### .select( startPoint : Vector3, endPoint : Vector3 ) : Array.<Object3D>

This method selects 3D objects in the scene based on the given start and end point. If no parameters are provided, the method uses the start and end values of the respective members.

**startPoint**

The start point.

**endPoint**

The end point.

**Returns:** The selected 3D objects.

<a id="Source"></a>

## Source

[examples/jsm/interactive/SelectionBox.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/interactive/SelectionBox.js)
