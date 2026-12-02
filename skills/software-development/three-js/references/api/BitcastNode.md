> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BitcastNode.html.md) · [API online](https://threejs.org/docs/pages/BitcastNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="BitcastNode"></a>

# BitcastNode

This node represents an operation that reinterprets the bit representation of a value in one type as a value in another type.

<a id="Constructor"></a>

## Constructor

### new BitcastNode( valueNode : Node, conversionType : string, inputType : string )

Constructs a new bitcast node.

**valueNode**

The value to convert.

**conversionType**

The type to convert to.

**inputType**

The expected input data type of the bitcast operation.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="conversionType"></a>

### .conversionType : string

The type the value will be converted to.

<a id="inputType"></a>

### .inputType : string

The expected input data type of the bitcast operation.

Default is `null`.

<a id="isBitcastNode"></a>

### .isBitcastNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="valueNode"></a>

### .valueNode : Node

The data to bitcast to a new type.

<a id="Source"></a>

## Source

[src/nodes/math/BitcastNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/BitcastNode.js)
