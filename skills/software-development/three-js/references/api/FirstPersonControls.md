> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FirstPersonControls.html.md) · [API online](https://threejs.org/docs/pages/FirstPersonControls.html)

*Inheritance: EventDispatcher → Controls →*

<a id="FirstPersonControls"></a>

# FirstPersonControls

This class is an alternative implementation of [FlyControls](FlyControls.md).

<a id="Import"></a>

## Import

FirstPersonControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FirstPersonControls } from 'three/addons/controls/FirstPersonControls.js';
```

<a id="Constructor"></a>

## Constructor

### new FirstPersonControls( object : Object3D, domElement : HTMLElement )

Constructs a new controls instance.

**object**

The object that is managed by the controls.

**domElement**

The HTML element used for event listeners.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="autoForward"></a>

### .autoForward : boolean

Whether the camera is automatically moved forward or not.

Default is `false`.

<a id="constrainVertical"></a>

### .constrainVertical : boolean

Whether or not looking around is vertically constrained by `verticalMin` and `verticalMax`.

Default is `false`.

<a id="dampingFactor"></a>

### .dampingFactor : number

How quickly the movement and look velocity catches up to the input. Lower values feel heavier (more inertia), `1` disables damping.

Default is `0.1`.

<a id="heightCoef"></a>

### .heightCoef : number

Determines how much faster the camera moves when it's y-component is near `heightMax`.

Default is `1`.

<a id="heightMax"></a>

### .heightMax : number

Upper camera height limit used for movement speed adjustment.

Default is `1`.

<a id="heightMin"></a>

### .heightMin : number

Lower camera height limit used for movement speed adjustment.

Default is `0`.

<a id="heightSpeed"></a>

### .heightSpeed : boolean

Whether or not the camera's height influences the forward movement speed. Use the properties `heightCoef`, `heightMin` and `heightMax` for configuration.

Default is `false`.

<a id="lookSpeed"></a>

### .lookSpeed : number

The look around speed.

Default is `0.005`.

<a id="lookVertical"></a>

### .lookVertical : boolean

Whether it's possible to vertically look around or not.

Default is `true`.

<a id="mouseDragOn"></a>

### .mouseDragOn : boolean (readonly)

Whether the mouse is pressed down or not.

Default is `false`.

<a id="movementSpeed"></a>

### .movementSpeed : number

The movement speed.

Default is `1`.

<a id="verticalMax"></a>

### .verticalMax : number

How far you can vertically look around, upper limit. Range is `0` to `Math.PI` in radians.

Default is `Math.PI`.

<a id="verticalMin"></a>

### .verticalMin : number

How far you can vertically look around, lower limit. Range is `0` to `Math.PI` in radians.

Default is `0`.

<a id="Methods"></a>

## Methods

<a id="handleResize"></a>

### .handleResize()

<a id="lookAt"></a>

### .lookAt( x : number | Vector3, y : number, z : number ) : FirstPersonControls

Rotates the camera towards the defined target position.

**x**

The x coordinate of the target position or alternatively a vector representing the target position.

**y**

The y coordinate of the target position.

**z**

The z coordinate of the target position.

**Returns:** A reference to this controls.

<a id="Source"></a>

## Source

[examples/jsm/controls/FirstPersonControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/FirstPersonControls.js)
