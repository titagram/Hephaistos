> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ChromaticAberrationNode.html.md) · [API online](https://threejs.org/docs/pages/ChromaticAberrationNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ChromaticAberrationNode"></a>

# ChromaticAberrationNode

Post processing node for applying chromatic aberration effect. This effect simulates the color fringing that occurs in real camera lenses by separating and offsetting the red, green, and blue channels.

<a id="Import"></a>

## Import

ChromaticAberrationNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { chromaticAberration } from 'three/addons/tsl/display/ChromaticAberrationNode.js';
```

<a id="Constructor"></a>

## Constructor

### new ChromaticAberrationNode( textureNode : TextureNode, strengthNode : Node, centerNode : Node, scaleNode : Node )

Constructs a new chromatic aberration node.

**textureNode**

The texture node that represents the input of the effect.

**strengthNode**

The strength of the chromatic aberration effect as a node.

**centerNode**

The center point of the effect as a node.

**scaleNode**

The scale factor for stepped scaling from center as a node.

<a id="Properties"></a>

## Properties

<a id="centerNode"></a>

### .centerNode : Node

A node holding the center point of the effect.

<a id="scaleNode"></a>

### .scaleNode : Node

A node holding the scale factor for stepped scaling.

<a id="strengthNode"></a>

### .strengthNode : Node

A node holding the strength of the effect.

<a id="textureNode"></a>

### .textureNode : texture

The texture node that represents the input of the effect.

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

[examples/jsm/tsl/display/ChromaticAberrationNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/ChromaticAberrationNode.js)
