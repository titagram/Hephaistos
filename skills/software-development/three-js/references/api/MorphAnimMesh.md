> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MorphAnimMesh.html.md) · [API online](https://threejs.org/docs/pages/MorphAnimMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="MorphAnimMesh"></a>

# MorphAnimMesh

A special type of an animated mesh with a simple interface for animation playback. It allows to playback just one animation without any transitions or fading between animation changes.

<a id="Import"></a>

## Import

MorphAnimMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MorphAnimMesh } from 'three/addons/misc/MorphAnimMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new MorphAnimMesh( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new morph anim mesh.

**geometry**

The mesh geometry.

**material**

The mesh material.

<a id="Properties"></a>

## Properties

<a id="activeAction"></a>

### .activeAction : AnimationAction

The current active animation action.

Default is `null`.

<a id="mixer"></a>

### .mixer : AnimationMixer

The internal animation mixer.

<a id="Methods"></a>

## Methods

<a id="playAnimation"></a>

### .playAnimation( label : string, fps : number )

Plays the defined animation clip. The implementation assumes the animation clips are stored in [Object3D#animations](Object3D.md#animations) or the geometry.

**label**

The name of the animation clip.

**fps**

The FPS of the animation clip.

<a id="setDirectionBackward"></a>

### .setDirectionBackward()

Sets the animation playback direction to "backward".

<a id="setDirectionForward"></a>

### .setDirectionForward()

Sets the animation playback direction to "forward".

<a id="updateAnimation"></a>

### .updateAnimation( delta : number )

Updates the animations of the mesh. Must be called inside the animation loop.

**delta**

The delta time in seconds.

<a id="Source"></a>

## Source

[examples/jsm/misc/MorphAnimMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/MorphAnimMesh.js)
