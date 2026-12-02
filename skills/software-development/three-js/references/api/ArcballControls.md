> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ArcballControls.html.md) · [API online](https://threejs.org/docs/pages/ArcballControls.html)

*Inheritance: EventDispatcher → Controls →*

<a id="ArcballControls"></a>

# ArcballControls

Arcball controls allow the camera to be controlled by a virtual trackball with full touch support and advanced navigation functionality. Cursor/finger positions and movements are mapped over a virtual trackball surface represented by a gizmo and mapped in intuitive and consistent camera movements. Dragging cursor/fingers will cause camera to orbit around the center of the trackball in a conservative way (returning to the starting point will make the camera return to its starting orientation).

In addition to supporting pan, zoom and pinch gestures, double clicking/tapping focuses on a point, intuitively moving the object's point of interest to the center of the virtual trackball. Focus allows a much better inspection and navigation in complex environment. Moreover Arcball controls allow FOV manipulation (in a vertigo-style method) and z-rotation. Saving and restoring of Camera State is supported also through clipboard (use ctrl+c and ctrl+v shortcuts for copy and paste the state).

Unlike [OrbitControls](OrbitControls.md) and [TrackballControls](TrackballControls.md), `ArcballControls` doesn't require `update()` to be called externally in an animation loop when animations are on.

<a id="Import"></a>

## Import

ArcballControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ArcballControls } from 'three/addons/controls/ArcballControls.js';
```

<a id="Constructor"></a>

## Constructor

### new ArcballControls( camera : Camera, domElement : HTMLElement, scene : Scene )

Constructs a new controls instance.

**camera**

The camera to be controlled. The camera must not be a child of another object, unless that object is the scene itself.

**domElement**

The HTML element used for event listeners.

Default is `null`.

**scene**

The scene rendered by the camera. If not given, gizmos cannot be shown.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="adjustNearFar"></a>

### .adjustNearFar : boolean

If set to `true`, the camera's near and far values will be adjusted every time zoom is performed trying to maintain the same visible portion given by initial near and far values. Only works with perspective cameras.

This feature only works as expected if the camera's initial state (position, near and far values) is correctly configured before creating the controls. Otherwise [ArcballControls#setCamera](#setCamera) must be called by the application.

Default is `false`.

<a id="cursorZoom"></a>

### .cursorZoom : boolean

Set to `true` to make zoom become cursor centered.

Default is `false`.

<a id="dampingFactor"></a>

### .dampingFactor : number

The damping inertia used if 'enableAnimations`is set to`true\`.

Default is `25`.

<a id="enableAnimations"></a>

### .enableAnimations : boolean

Set to `true` to enable animations for rotation (damping) and focus operation.

Default is `true`.

<a id="enableFocus"></a>

### .enableFocus : boolean

Enable or disable camera focusing on double-tap (or click) operations.

Default is `true`.

<a id="enableGizmos"></a>

### .enableGizmos : boolean

Enable or disable gizmos.

Default is `true`.

<a id="enableGrid"></a>

### .enableGrid : boolean

If set to `true`, a grid will appear when panning operation is being performed (desktop interaction only).

Default is `false`.

<a id="enablePan"></a>

### .enablePan : boolean

Enable or disable camera panning.

Default is `true`.

<a id="enableRotate"></a>

### .enableRotate : boolean

Enable or disable camera rotation.

Default is `true`.

<a id="enableZoom"></a>

### .enableZoom : boolean

Enable or disable camera zoom.

Default is `true`.

<a id="focusAnimationTime"></a>

### .focusAnimationTime : number

Duration of focus animations in ms.

Default is `500`.

<a id="maxDistance"></a>

### .maxDistance : number

How far you can dolly out. For perspective cameras only.

Default is `Infinity`.

<a id="maxFov"></a>

### .maxFov : number

The maximum FOV in degrees.

Default is `90`.

<a id="maxZoom"></a>

### .maxZoom : number

How far you can zoom out. For orthographic cameras only.

Default is `Infinity`.

<a id="minDistance"></a>

### .minDistance : number

How far you can dolly in. For perspective cameras only.

Default is `0`.

<a id="minFov"></a>

### .minFov : number

The minimum FOV in degrees.

Default is `5`.

<a id="minZoom"></a>

### .minZoom : number

How far you can zoom in. For orthographic cameras only.

Default is `0`.

<a id="mouseActions"></a>

### .mouseActions : Array.<Object>

Holds the mouse actions of this controls. This property is maintained by the methods `setMouseAction()` and `unsetMouseAction()`.

<a id="radiusFactor"></a>

### .radiusFactor : number

The size of the gizmo relative to the screen width and height.

Default is `0.67`.

<a id="rotateSpeed"></a>

### .rotateSpeed : number

Speed of rotation.

Default is `1`.

<a id="scaleFactor"></a>

### .scaleFactor : number

The scaling factor used when performing zoom operation.

Default is `1.1`.

<a id="scene"></a>

### .scene : Scene

The scene rendered by the camera. If not given, gizmos cannot be shown.

Default is `null`.

<a id="target"></a>

### .target : Vector3

The control's focus point.

<a id="wMax"></a>

### .wMax : number

Maximum angular velocity allowed on rotation animation start.

Default is `20`.

<a id="Methods"></a>

## Methods

<a id="activateGizmos"></a>

### .activateGizmos( isActive : boolean )

Makes rotation gizmos more or less visible.

**isActive**

If set to `true`, gizmos are more visible.

<a id="copyState"></a>

### .copyState()

Copy the current state to clipboard (as a readable JSON text).

<a id="disposeGrid"></a>

### .disposeGrid()

Removes the grid from the scene.

<a id="getRaycaster"></a>

### .getRaycaster() : Raycaster

Returns the raycaster that is used for user interaction. This object is shared between all instances of `ArcballControls`.

**Returns:** The internal raycaster.

<a id="pasteState"></a>

### .pasteState()

Set the controls state from the clipboard, assumes that the clipboard stores a JSON text as saved from `copyState()`.

### .reset()

Resets the controls.

<a id="saveState"></a>

### .saveState()

Saves the current state of the control. This can later be recover with `reset()`.

<a id="setCamera"></a>

### .setCamera( camera : Camera )

Sets the camera to be controlled. Must be called in order to set a new camera to be controlled.

**camera**

The camera to be controlled.

<a id="setGizmosVisible"></a>

### .setGizmosVisible( value : boolean )

Sets gizmos visibility.

**value**

Value of gizmos visibility.

<a id="setMouseAction"></a>

### .setMouseAction( operation : 'PAN' | 'ROTATE' | 'ZOOM' | 'FOV', mouse : 0 | 1 | 2 | 'WHEEL', key : 'CTRL' | 'SHIFT' ) : boolean

Set a new mouse action by specifying the operation to be performed and a mouse/key combination. In case of conflict, replaces the existing one.

**operation**

The operation to be performed ('PAN', 'ROTATE', 'ZOOM', 'FOV').

**mouse**

A mouse button (0, 1, 2) or 'WHEEL' for wheel notches.

**key**

The keyboard modifier ('CTRL', 'SHIFT') or null if key is not needed.

Default is `null`.

**Returns:** `true` if the mouse action has been successfully added, `false` otherwise.

<a id="setTbRadius"></a>

### .setTbRadius( value : number )

Sets gizmos radius factor and redraws gizmos.

**value**

Value of radius factor.

<a id="unsetMouseAction"></a>

### .unsetMouseAction( mouse : 0 | 1 | 2 | 'WHEEL', key : 'CTRL' | 'SHIFT' ) : boolean

Remove a mouse action by specifying its mouse/key combination.

**mouse**

A mouse button (0, 1, 2) or 'WHEEL' for wheel notches.

**key**

The keyboard modifier ('CTRL', 'SHIFT') or null if key is not needed.

Default is `null`.

**Returns:** `true` if the operation has been successfully removed, `false` otherwise.

<a id="Events"></a>

## Events

### .change

Fires when the camera has been transformed by the controls.

<a id="Type"></a>

##### Type:

*   Object

### .end

Fires when an interaction has finished.

##### Type:

*   Object

### .start

Fires when an interaction was initiated.

##### Type:

*   Object

<a id="Source"></a>

## Source

[examples/jsm/controls/ArcballControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/ArcballControls.js)
