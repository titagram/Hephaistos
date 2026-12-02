> Three.js r187 · Addons / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationClipCreator.html.md) · [API online](https://threejs.org/docs/pages/AnimationClipCreator.html)

<a id="AnimationClipCreator"></a>

# AnimationClipCreator

A utility class with factory methods for creating basic animation clips.

<a id="Import"></a>

## Import

AnimationClipCreator is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { AnimationClipCreator } from 'three/addons/animation/AnimationClipCreator.js';
```

## Static Methods

<a id="CreateMaterialColorAnimation"></a>

### .CreateMaterialColorAnimation( duration : number, colors : Array.<Color> ) : AnimationClip

Creates an animation clip that animates the `color` property of a 3D object's material.

**duration**

The duration of the animation.

**colors**

An array of colors that should be sequentially animated.

**Returns:** The created animation clip.

<a id="CreatePulsationAnimation"></a>

### .CreatePulsationAnimation( duration : number, pulseScale : number ) : AnimationClip

Creates an animation clip that scales a 3D object in a pulse pattern in the given period.

**duration**

The duration of the animation.

**pulseScale**

The scale of the pulse.

**Returns:** The created animation clip.

<a id="CreateRotationAnimation"></a>

### .CreateRotationAnimation( period : number, axis : 'x' | 'y' | 'z' ) : AnimationClip

Creates an animation clip that rotates a 3D object 360 degrees in the given period of time around the given axis.

**period**

The duration of the animation.

**axis**

The axis of rotation.

Default is `'x'`.

**Returns:** The created animation clip.

<a id="CreateScaleAxisAnimation"></a>

### .CreateScaleAxisAnimation( period : number, axis : 'x' | 'y' | 'z' ) : AnimationClip

Creates an animation clip that scales a 3D object from `0` to `1` in the given period of time along the given axis.

**period**

The duration of the animation.

**axis**

The axis to scale the 3D object along.

Default is `'x'`.

**Returns:** The created animation clip.

<a id="CreateShakeAnimation"></a>

### .CreateShakeAnimation( duration : number, shakeScale : Vector3 ) : AnimationClip

Creates an animation clip that translates a 3D object in a shake pattern in the given period.

**duration**

The duration of the animation.

**shakeScale**

The scale of the shake.

**Returns:** The created animation clip.

<a id="CreateVisibilityAnimation"></a>

### .CreateVisibilityAnimation( duration : number ) : AnimationClip

Creates an animation clip that toggles the visibility of a 3D object.

**duration**

The duration of the animation.

**Returns:** The created animation clip.

<a id="Source"></a>

## Source

[examples/jsm/animation/AnimationClipCreator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/animation/AnimationClipCreator.js)
