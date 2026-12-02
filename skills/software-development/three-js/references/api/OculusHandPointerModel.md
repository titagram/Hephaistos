> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OculusHandPointerModel.html.md) · [API online](https://threejs.org/docs/pages/OculusHandPointerModel.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="OculusHandPointerModel"></a>

# OculusHandPointerModel

Represents an Oculus hand pointer model.

<a id="Import"></a>

## Import

OculusHandPointerModel is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OculusHandPointerModel } from 'three/addons/webxr/OculusHandPointerModel.js';
```

<a id="Constructor"></a>

## Constructor

### new OculusHandPointerModel( hand : Group, controller : Group )

Constructs a new Oculus hand model.

**hand**

The hand controller.

**controller**

The WebXR controller in target ray space.

<a id="Properties"></a>

## Properties

<a id="attached"></a>

### .attached : boolean

Whether the model is attached or not.

Default is `false`.

<a id="controller"></a>

### .controller : Group

The WebXR controller in target ray space.

<a id="cursorObject"></a>

### .cursorObject : Mesh

The cursor object.

Default is `null`.

<a id="hand"></a>

### .hand : Group

The hand controller.

<a id="pinched"></a>

### .pinched : boolean

Whether the model is pinched or not.

Default is `false`.

<a id="pointerGeometry"></a>

### .pointerGeometry : BufferGeometry

The pointer geometry.

Default is `null`.

<a id="pointerMesh"></a>

### .pointerMesh : Mesh

The pointer mesh.

Default is `null`.

<a id="pointerObject"></a>

### .pointerObject : Object3D

The pointer object that holds the pointer mesh.

Default is `null`.

<a id="raycaster"></a>

### .raycaster : Raycaster

The internal raycaster used for detecting intersections.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="checkIntersections"></a>

### .checkIntersections( objects : Array.<Object3D>, recursive : boolean )

Checks for intersections between the model's raycaster and the given objects. The method updates the cursor object to the intersection point.

**objects**

The 3D objects to check for intersection with the ray.

**recursive**

If set to `true`, it also checks all descendants. Otherwise it only checks intersection with the object.

Default is `false`.

<a id="createPointer"></a>

### .createPointer()

Creates a pointer mesh and adds it to this model.

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Object3D#dispose](Object3D.md#dispose)

<a id="intersectObject"></a>

### .intersectObject( object : Object3D, recursive : boolean ) : Array.<Raycaster~Intersection>

Performs an intersection test with the model's raycaster and the given object.

**object**

The 3D object to check for intersection with the ray.

**recursive**

If set to `true`, it also checks all descendants. Otherwise it only checks intersection with the object.

Default is `true`.

**Returns:** An array holding the intersection points.

<a id="intersectObjects"></a>

### .intersectObjects( objects : Array.<Object3D>, recursive : boolean ) : Array.<Raycaster~Intersection>

Performs an intersection test with the model's raycaster and the given objects.

**objects**

The 3D objects to check for intersection with the ray.

**recursive**

If set to `true`, it also checks all descendants. Otherwise it only checks intersection with the object.

Default is `true`.

**Returns:** An array holding the intersection points.

<a id="isAttached"></a>

### .isAttached() : boolean

Returns `true` is the model is attached.

**Returns:** Whether the model is attached or not.

<a id="isPinched"></a>

### .isPinched() : boolean

Returns `true` is the model is pinched.

**Returns:** Whether the model is pinched or not.

<a id="setAttached"></a>

### .setAttached( attached : boolean )

Sets the attached state.

**attached**

Whether the model is attached or not.

<a id="setCursor"></a>

### .setCursor( distance : number )

Sets the cursor to the given distance.

**distance**

The distance to set the cursor to.

<a id="updateMatrixWorld"></a>

### .updateMatrixWorld( force : boolean )

Overwritten with a custom implementation. Makes sure the internal pointer and raycaster are updated.

**force**

When set to `true`, a recomputation of world matrices is forced even when [Object3D#matrixWorldAutoUpdate](Object3D.md#matrixWorldAutoUpdate) is set to `false`.

Default is `false`.

**Overrides:** [Object3D#updateMatrixWorld](Object3D.md#updateMatrixWorld)

<a id="Source"></a>

## Source

[examples/jsm/webxr/OculusHandPointerModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/OculusHandPointerModel.js)
