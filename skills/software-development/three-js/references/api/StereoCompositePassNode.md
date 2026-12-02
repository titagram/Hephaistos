> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StereoCompositePassNode.html.md) · [API online](https://threejs.org/docs/pages/StereoCompositePassNode.html)

*Inheritance: EventDispatcher → Node → PassNode →*

<a id="StereoCompositePassNode"></a>

# StereoCompositePassNode

A special (abstract) render pass node that renders the scene as a stereoscopic image. Unlike [StereoPassNode](StereoPassNode.md), this node merges the image for the left and right eye into a single one. That is required for effects like anaglyph or parallax barrier.

<a id="Import"></a>

## Import

StereoCompositePassNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { StereoCompositePassNode } from 'three/addons/tsl/display/StereoCompositePassNode.js';
```

<a id="Constructor"></a>

## Constructor

### new StereoCompositePassNode( scene : Scene, camera : Camera ) (abstract)

Constructs a new stereo composite pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="Properties"></a>

## Properties

<a id="isStereoCompositePassNode"></a>

### .isStereoCompositePassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="stereo"></a>

### .stereo : StereoCamera

The internal stereo camera that is used to render the scene.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the pass is no longer required.

**Overrides:** [PassNode#dispose](PassNode.md#dispose)

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the pass.

**width**

The width of the pass.

**height**

The height of the pass.

**Overrides:** [PassNode#setSize](PassNode.md#setSize)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to render the effect once per frame.

**frame**

The current node frame.

**Overrides:** [PassNode#updateBefore](https://threejs.org/docs/pages/PassNode.html#updateBefore)

<a id="updateStereoCamera"></a>

### .updateStereoCamera( coordinateSystem : number )

Updates the internal stereo camera.

**coordinateSystem**

The current coordinate system.

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/StereoCompositePassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/StereoCompositePassNode.js)
