> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MorphBlendMesh.html.md) · [API online](https://threejs.org/docs/pages/MorphBlendMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="MorphBlendMesh"></a>

# MorphBlendMesh

A special type of an animated mesh with a more advanced interface for animation playback. Unlike [MorphAnimMesh](MorphAnimMesh.md). It allows to playback more than one morph animation at the same time but without fading options.

<a id="Import"></a>

## Import

MorphBlendMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MorphBlendMesh } from 'three/addons/misc/MorphBlendMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new MorphBlendMesh( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new morph blend mesh.

**geometry**

The mesh geometry.

**material**

The mesh material.

<a id="Properties"></a>

## Properties

<a id="animationsList"></a>

### .animationsList : Array.<Object>

A list of animations.

<a id="animationsMap"></a>

### .animationsMap : Object.<string, Object>

A dictionary of animations.

<a id="Methods"></a>

## Methods

<a id="autoCreateAnimations"></a>

### .autoCreateAnimations( fps : number )

Automatically creates animations based on the values in [Mesh#morphTargetDictionary](Mesh.md#morphTargetDictionary).

**fps**

The FPS of all animations.

<a id="createAnimation"></a>

### .createAnimation( name : string, start : number, end : number, fps : number )

Creates a new animation.

**name**

The animation name.

**start**

The start time.

**end**

The end time.

**fps**

The FPS.

<a id="getAnimationDuration"></a>

### .getAnimationDuration( name : string ) : number

Returns the duration for the defined animation.

**name**

The animation name.

**Returns:** The duration.

<a id="getAnimationTime"></a>

### .getAnimationTime( name : string ) : number

Returns the time for the defined animation.

**name**

The animation name.

**Returns:** The time.

<a id="playAnimation"></a>

### .playAnimation( name : string )

Plays the defined animation.

**name**

The animation name.

<a id="setAnimationDirectionBackward"></a>

### .setAnimationDirectionBackward( name : string )

Sets the animation playback direction to "backward" for the defined animation.

**name**

The animation name.

<a id="setAnimationDirectionForward"></a>

### .setAnimationDirectionForward( name : string )

Sets the animation playback direction to "forward" for the defined animation.

**name**

The animation name.

<a id="setAnimationDuration"></a>

### .setAnimationDuration( name : string, duration : number )

Sets the duration to the given value for the defined animation.

**name**

The animation name.

**duration**

The duration to set.

<a id="setAnimationFPS"></a>

### .setAnimationFPS( name : string, fps : number )

Sets the FPS to the given value for the defined animation.

**name**

The animation name.

**fps**

The FPS to set.

<a id="setAnimationTime"></a>

### .setAnimationTime( name : string, time : number )

Sets the time to the given value for the defined animation.

**name**

The animation name.

**time**

The time to set.

<a id="setAnimationWeight"></a>

### .setAnimationWeight( name : string, weight : number )

Sets the weight to the given value for the defined animation.

**name**

The animation name.

**weight**

The weight to set.

<a id="stopAnimation"></a>

### .stopAnimation( name : string )

Stops the defined animation.

**name**

The animation name.

<a id="update"></a>

### .update( delta : number )

Updates the animations of the mesh.

**delta**

The delta time in seconds.

<a id="Source"></a>

## Source

[examples/jsm/misc/MorphBlendMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/MorphBlendMesh.js)
