> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationPathHelper.html.md) · [API online](https://threejs.org/docs/pages/AnimationPathHelper.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="AnimationPathHelper"></a>

# AnimationPathHelper

Visualizes the motion path of an animated object based on position keyframes from an AnimationClip.

## Code Example

```js
const clip = model.animations[ 0 ];
const helper = new AnimationPathHelper( model, clip, object );
scene.add( helper );
```

<a id="Import"></a>

## Import

AnimationPathHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { AnimationPathHelper } from 'three/addons/helpers/AnimationPathHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new AnimationPathHelper( root : Object3D, clip : AnimationClip, object : Object3D, options : Object )

Constructs a new animation path helper.

**root**

The root object containing the animation clips.

**clip**

The animation clip containing position keyframes.

**object**

The specific object to show the path for.

**options**

Configuration options.

Default is `{}`.

**color**

The path line color.

Default is `0x00ff00`.

**markerColor**

The keyframe marker color.

Default is `0xff0000`.

**divisions**

Number of samples for smooth path interpolation.

Default is `100`.

**showMarkers**

Whether to show markers at keyframe positions.

Default is `true`.

**markerSize**

Size of keyframe markers in pixels.

Default is `5`.

<a id="Properties"></a>

## Properties

<a id="clip"></a>

### .clip : AnimationClip

The animation clip containing position keyframes.

<a id="divisions"></a>

### .divisions : number

Number of samples for smooth path interpolation.

Default is `100`.

<a id="isAnimationPathHelper"></a>

### .isAnimationPathHelper : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="line"></a>

### .line : Line

The line representing the animation path.

<a id="object"></a>

### .object : Object3D

The object whose path is being visualized.

<a id="points"></a>

### .points : Points | null

Points marking keyframe positions.

<a id="root"></a>

### .root : Object3D

The root object containing the animation clips.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance.

**Overrides:** [Object3D#dispose](Object3D.md#dispose)

<a id="setColor"></a>

### .setColor( color : number | Color | string )

Sets the path line color.

**color**

The new color.

<a id="setMarkerColor"></a>

### .setMarkerColor( color : number | Color | string )

Sets the keyframe marker color.

**color**

The new color.

<a id="updateMatrixWorld"></a>

### .updateMatrixWorld( force : boolean )

Updates the helper's transform to match the object's parent.

**force**

Force matrix update.

**Overrides:** [Object3D#updateMatrixWorld](Object3D.md#updateMatrixWorld)

<a id="Source"></a>

## Source

[examples/jsm/helpers/AnimationPathHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/AnimationPathHelper.js)
