> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Lut3DNode.html.md) · [API online](https://threejs.org/docs/pages/Lut3DNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="Lut3DNode"></a>

# Lut3DNode

A post processing node for color grading via lookup tables.

<a id="Import"></a>

## Import

Lut3DNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { lut3D } from 'three/addons/tsl/display/Lut3DNode.js';
```

<a id="Constructor"></a>

## Constructor

### new Lut3DNode( inputNode : Node, lutNode : TextureNode, size : number, intensityNode : Node.<float> )

Constructs a new LUT node.

**inputNode**

The node that represents the input of the effect.

**lutNode**

A texture node that represents the lookup table.

**size**

The size of the lookup table.

**intensityNode**

Controls the intensity of the effect.

<a id="Properties"></a>

## Properties

<a id="inputNode"></a>

### .inputNode : Node

The node that represents the input of the effect.

<a id="intensityNode"></a>

### .intensityNode : Node.<float>

Controls the intensity of the effect.

<a id="lutNode"></a>

### .lutNode : TextureNode

A texture node that represents the lookup table.

<a id="size"></a>

### .size : UniformNode.<float>

The size of the lookup table.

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

[examples/jsm/tsl/display/Lut3DNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/Lut3DNode.js)
