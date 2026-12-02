> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SobelOperatorNode.html.md) · [API online](https://threejs.org/docs/pages/SobelOperatorNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SobelOperatorNode"></a>

# SobelOperatorNode

Post processing node for detecting edges with a sobel filter. A sobel filter should be applied after tone mapping and output color space conversion.

<a id="Import"></a>

## Import

SobelOperatorNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { sobel } from 'three/addons/tsl/display/SobelOperatorNode.js';
```

<a id="Constructor"></a>

## Constructor

### new SobelOperatorNode( textureNode : TextureNode )

Constructs a new sobel operator node.

**textureNode**

The texture node that represents the input of the effect.

<a id="Properties"></a>

## Properties

<a id="textureNode"></a>

### .textureNode : TextureNode

The texture node that represents the input of the effect.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node updates its internal uniforms once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="Methods"></a>

## Methods

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : ShaderCallNodeInternal

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to update the effect's uniforms once per frame.

**frame**

The current node frame.

**Overrides:** [Node#updateBefore](Node.md#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/SobelOperatorNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/SobelOperatorNode.js)
