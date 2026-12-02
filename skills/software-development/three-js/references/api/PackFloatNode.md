> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PackFloatNode.html.md) · [API online](https://threejs.org/docs/pages/PackFloatNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="PackFloatNode"></a>

# PackFloatNode

This node represents an operation that packs floating-point values of a vector into an unsigned 32-bit integer

<a id="Constructor"></a>

## Constructor

### new PackFloatNode( encoding : 'snorm' | 'unorm' | 'float16', vectorNode : Node )

**encoding**

The numeric encoding that describes how the float values are mapped to the integer range.

**vectorNode**

The vector node to be packed

<a id="Properties"></a>

## Properties

<a id="encoding"></a>

### .encoding : string

The numeric encoding.

<a id="isPackFloatNode"></a>

### .isPackFloatNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="layout"></a>

### .layout : '2x16' | '4x8'

The component layout of the packed integer.

Default is `'2x16'`.

<a id="vectorNode"></a>

### .vectorNode : Node

The vector to be packed.

<a id="Source"></a>

## Source

[src/nodes/math/PackFloatNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/PackFloatNode.js)
