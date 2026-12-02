> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StereoPassNode.html.md) · [API online](https://threejs.org/docs/pages/StereoPassNode.html)

*Inheritance: EventDispatcher → Node → PassNode →*

<a id="StereoPassNode"></a>

# StereoPassNode

A special render pass node that renders the scene as a stereoscopic image.

<a id="Import"></a>

## Import

StereoPassNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { stereoPass } from 'three/addons/tsl/display/StereoPassNode.js';
```

<a id="Constructor"></a>

## Constructor

### new StereoPassNode( scene : Scene, camera : Camera )

Constructs a new stereo pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="Properties"></a>

## Properties

<a id="isStereoPassNode"></a>

### .isStereoPassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="stereo"></a>

### .stereo : StereoCamera

The internal stereo camera that is used to render the scene.

<a id="Methods"></a>

## Methods

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to render the stereo effect once per frame.

**frame**

The current node frame.

**Overrides:** [PassNode#updateBefore](https://threejs.org/docs/pages/PassNode.html#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/StereoPassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/StereoPassNode.js)
