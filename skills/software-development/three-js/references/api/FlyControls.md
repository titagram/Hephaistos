> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FlyControls.html.md) · [API online](https://threejs.org/docs/pages/FlyControls.html)

*Inheritance: EventDispatcher → Controls →*

<a id="FlyControls"></a>

# FlyControls

This class enables a navigation similar to fly modes in DCC tools like Blender. You can arbitrarily transform the camera in 3D space without any limitations (e.g. focus on a specific target).

<a id="Import"></a>

## Import

FlyControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FlyControls } from 'three/addons/controls/FlyControls.js';
```

<a id="Constructor"></a>

## Constructor

### new FlyControls( object : Object3D, domElement : HTMLElement )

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

If set to `true`, the camera automatically moves forward (and does not stop) when initially translated.

Default is `false`.

<a id="dragToLook"></a>

### .dragToLook : boolean

If set to `true`, you can only look around by performing a drag interaction.

Default is `false`.

<a id="movementSpeed"></a>

### .movementSpeed : number

The movement speed.

Default is `1`.

<a id="rollSpeed"></a>

### .rollSpeed : number

The rotation speed.

Default is `0.005`.

<a id="Events"></a>

## Events

### .change

Fires when the camera has been transformed by the controls.

<a id="Type"></a>

##### Type:

*   Object

<a id="Source"></a>

## Source

[examples/jsm/controls/FlyControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/FlyControls.js)
