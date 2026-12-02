> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TransitionNode.html.md) · [API online](https://threejs.org/docs/pages/TransitionNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="TransitionNode"></a>

# TransitionNode

Post processing node for creating a transition effect between scenes.

<a id="Import"></a>

## Import

TransitionNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { transition } from 'three/addons/tsl/display/TransitionNode.js';
```

<a id="Constructor"></a>

## Constructor

### new TransitionNode( textureNodeA : TextureNode, textureNodeB : TextureNode, mixTextureNode : TextureNode, mixRatioNode : Node.<float>, thresholdNode : Node.<float>, useTextureNode : Node.<float> )

Constructs a new transition node.

**textureNodeA**

A texture node that represents the beauty pass of the first scene.

**textureNodeB**

A texture node that represents the beauty pass of the second scene.

**mixTextureNode**

A texture node that defines how the transition effect should look like.

**mixRatioNode**

The interpolation factor that controls the mix.

**thresholdNode**

Can be used to tweak the linear interpolation.

**useTextureNode**

Whether `mixTextureNode` should influence the transition or not.

<a id="Properties"></a>

## Properties

<a id="mixRatioNode"></a>

### .mixRatioNode : Node.<float>

The interpolation factor that controls the mix.

<a id="mixTextureNode"></a>

### .mixTextureNode : TextureNode

A texture that defines how the transition effect should look like.

<a id="textureNodeA"></a>

### .textureNodeA : TextureNode

A texture node that represents the beauty pass of the first scene.

<a id="textureNodeB"></a>

### .textureNodeB : TextureNode

A texture node that represents the beauty pass of the second scene.

<a id="thresholdNode"></a>

### .thresholdNode : Node.<float>

Can be used to tweak the linear interpolation.

<a id="useTextureNode"></a>

### .useTextureNode : Node.<float>

Whether `mixTextureNode` should influence the transition or not.

<a id="Methods"></a>

## Methods

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : ShaderCallNodeInternal

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/TransitionNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/TransitionNode.js)
