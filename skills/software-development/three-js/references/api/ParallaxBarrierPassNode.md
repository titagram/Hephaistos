> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ParallaxBarrierPassNode.html.md) · [API online](https://threejs.org/docs/pages/ParallaxBarrierPassNode.html)

*Inheritance: EventDispatcher → Node → PassNode → StereoCompositePassNode →*

<a id="ParallaxBarrierPassNode"></a>

# ParallaxBarrierPassNode

A render pass node that creates a parallax barrier effect.

<a id="Import"></a>

## Import

ParallaxBarrierPassNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { parallaxBarrierPass } from 'three/addons/tsl/display/ParallaxBarrierPassNode.js';
```

<a id="Constructor"></a>

## Constructor

### new ParallaxBarrierPassNode( scene : Scene, camera : Camera )

Constructs a new parallax barrier pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="Properties"></a>

## Properties

<a id="isParallaxBarrierPassNode"></a>

### .isParallaxBarrierPassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : PassTextureNode

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [StereoCompositePassNode#setup](https://threejs.org/docs/pages/StereoCompositePassNode.html#setup)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/ParallaxBarrierPassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/ParallaxBarrierPassNode.js)
