> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DotScreenNode.html.md) · [API online](https://threejs.org/docs/pages/DotScreenNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="DotScreenNode"></a>

# DotScreenNode

Post processing node for creating dot-screen effect.

<a id="Import"></a>

## Import

DotScreenNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { dotScreen } from 'three/addons/tsl/display/DotScreenNode.js';
```

<a id="Constructor"></a>

## Constructor

### new DotScreenNode( inputNode : Node, angle : number | Node.<float>, scale : number | Node.<float> )

Constructs a new dot screen node.

**inputNode**

The node that represents the input of the effect.

**angle**

The rotation of the effect in radians.

Default is `1.57`.

**scale**

The scale of the effect. A higher value means smaller dots.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="angle"></a>

### .angle : Node.<float>

The rotation of the effect in radians.

<a id="inputNode"></a>

### .inputNode : Node

The node that represents the input of the effect.

<a id="scale"></a>

### .scale : Node.<float>

The scale of the effect. A higher value means smaller dots.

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

[examples/jsm/tsl/display/DotScreenNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/DotScreenNode.js)
