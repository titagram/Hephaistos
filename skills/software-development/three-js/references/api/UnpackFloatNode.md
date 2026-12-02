> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UnpackFloatNode.html.md) · [API online](https://threejs.org/docs/pages/UnpackFloatNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="UnpackFloatNode"></a>

# UnpackFloatNode

This node represents an operation that unpacks values from a 32-bit unsigned integer, reinterpreting the results as a floating-point vector

<a id="Constructor"></a>

## Constructor

### new UnpackFloatNode( encoding : 'snorm' | 'unorm' | 'float16', uintNode : Node )

**encoding**

The numeric encoding that describes how the integer values are mapped to the float range

**uintNode**

The uint node to be unpacked

<a id="Properties"></a>

## Properties

<a id="encoding"></a>

### .encoding : string

The numeric encoding.

<a id="isUnpackFloatNode"></a>

### .isUnpackFloatNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="layout"></a>

### .layout : '2x16' | '4x8'

The component layout of the packed integer.

Default is `'2x16'`.

<a id="uintNode"></a>

### .uintNode : Node

The unsigned integer to be unpacked.

<a id="Source"></a>

## Source

[src/nodes/math/UnpackFloatNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/UnpackFloatNode.js)
