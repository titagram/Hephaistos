> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OculusHandModel.html.md) · [API online](https://threejs.org/docs/pages/OculusHandModel.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="OculusHandModel"></a>

# OculusHandModel

Represents an Oculus hand model.

<a id="Import"></a>

## Import

OculusHandModel is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OculusHandModel } from 'three/addons/webxr/OculusHandModel.js';
```

<a id="Constructor"></a>

## Constructor

### new OculusHandModel( controller : Group, loader : Loader, onLoad : function )

Constructs a new Oculus hand model.

**controller**

The hand controller.

**loader**

A loader that is used to load hand models.

Default is `null`.

**onLoad**

A callback that is executed when a hand model has been loaded.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="controller"></a>

### .controller : Group

The hand controller.

<a id="envMap"></a>

### .envMap : Texture

The model's environment map.

Default is `null`.

<a id="loader"></a>

### .loader : Loader

A loader that is used to load hand models.

Default is `null`.

<a id="mesh"></a>

### .mesh : Mesh

The model mesh.

Default is `null`.

<a id="motionController"></a>

### .motionController : MotionController

The motion controller.

Default is `null`.

<a id="onLoad"></a>

### .onLoad : function

A callback that is executed when a hand model has been loaded.

Default is `null`.

<a id="path"></a>

### .path : string

The path to the model repository.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="checkButton"></a>

### .checkButton( button : Object )

Executed actions depending on the interaction state with the given button.

**button**

The button.

<a id="getPointerPosition"></a>

### .getPointerPosition() : Vector3

Returns the pointer position which is the position of the index finger tip.

**Returns:** The pointer position. Returns `null` if not index finger tip joint was found.

<a id="intersectBoxObject"></a>

### .intersectBoxObject( boxObject : Mesh ) : boolean

Returns `true` if the current pointer position (the index finger tip) intersections with the given box object.

**boxObject**

The box object.

**Returns:** Whether an intersection was found or not.

<a id="updateMatrixWorld"></a>

### .updateMatrixWorld( force : boolean )

Overwritten with a custom implementation. Makes sure the motion controller updates the mesh.

**force**

When set to `true`, a recomputation of world matrices is forced even when [Object3D#matrixWorldAutoUpdate](Object3D.md#matrixWorldAutoUpdate) is set to `false`.

Default is `false`.

**Overrides:** [Object3D#updateMatrixWorld](Object3D.md#updateMatrixWorld)

<a id="Source"></a>

## Source

[examples/jsm/webxr/OculusHandModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/OculusHandModel.js)
