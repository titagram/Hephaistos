> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TrackballControls.html.md) · [API online](https://threejs.org/docs/pages/TrackballControls.html)

*Inheritance: EventDispatcher → Controls →*

<a id="TrackballControls"></a>

# TrackballControls

This class is similar to [OrbitControls](OrbitControls.md). However, it does not maintain a constant camera `up` vector. That means if the camera orbits over the “north” and “south” poles, it does not flip to stay "right side up".

<a id="Import"></a>

## Import

TrackballControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TrackballControls } from 'three/addons/controls/TrackballControls.js';
```

<a id="Constructor"></a>

## Constructor

### new TrackballControls( object : Object3D, domElement : HTMLElement )

Constructs a new controls instance.

**object**

The object that is managed by the controls.

**domElement**

The HTML element used for event listeners.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="dynamicDampingFactor"></a>

### .dynamicDampingFactor : number

Defines the intensity of damping. Only considered if `staticMoving` is set to `false`.

Default is `0.2`.

<a id="keys"></a>

### .keys : Array.<string>

This array holds keycodes for controlling interactions.

*   When the first defined key is pressed, all mouse interactions (left, middle, right) performs orbiting.
*   When the second defined key is pressed, all mouse interactions (left, middle, right) performs zooming.
*   When the third defined key is pressed, all mouse interactions (left, middle, right) performs panning.

Default is _KeyA, KeyS, KeyD_ which represents A, S, D.

**Overrides:** [Controls#keys](Controls.md#keys)

<a id="maxDistance"></a>

### .maxDistance : number

How far you can dolly out (perspective camera only).

Default is `Infinity`.

<a id="maxZoom"></a>

### .maxZoom : number

How far you can zoom out (orthographic camera only).

Default is `Infinity`.

<a id="minDistance"></a>

### .minDistance : number

How far you can dolly in (perspective camera only).

Default is `0`.

<a id="minZoom"></a>

### .minZoom : number

How far you can zoom in (orthographic camera only).

Default is `0`.

<a id="mouseButtons"></a>

### .mouseButtons : Object

This object contains references to the mouse actions used by the controls.

```js
controls.mouseButtons = {
	LEFT: THREE.MOUSE.ROTATE,
	MIDDLE: THREE.MOUSE.DOLLY,
	RIGHT: THREE.MOUSE.PAN
}
```

**Overrides:** [Controls#mouseButtons](Controls.md#mouseButtons)

<a id="multiTouchRoll"></a>

### .multiTouchRoll : boolean

Whether two finger twist gesture rolls the camera around its view axis or not.

Default is `false`.

<a id="noPan"></a>

### .noPan : boolean

Whether panning is disabled or not.

Default is `false`.

<a id="noRotate"></a>

### .noRotate : boolean

Whether rotation is disabled or not.

Default is `false`.

<a id="noZoom"></a>

### .noZoom : boolean

Whether zooming is disabled or not.

Default is `false`.

<a id="panSpeed"></a>

### .panSpeed : number

The pan speed.

Default is `0.3`.

<a id="rollSpeed"></a>

### .rollSpeed : number

The roll speed used for multi-touch roll.

Default is `1`.

<a id="rotateSpeed"></a>

### .rotateSpeed : number

The rotation speed.

Default is `1`.

<a id="screen"></a>

### .screen : Object (readonly)

Represents the properties of the screen. Automatically set when `handleResize()` is called.

<a id="staticMoving"></a>

### .staticMoving : boolean

Whether damping is disabled or not.

Default is `false`.

<a id="target"></a>

### .target : Vector3

The focus point of the controls.

<a id="zoomSpeed"></a>

### .zoomSpeed : number

The zoom speed.

Default is `1.2`.

<a id="Methods"></a>

## Methods

<a id="handleResize"></a>

### .handleResize()

Must be called if the application window is resized.

### .reset()

Resets the controls to its initial state.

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

[examples/jsm/controls/TrackballControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/TrackballControls.js)
