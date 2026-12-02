> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ConvertNode.html.md) · [API online](https://threejs.org/docs/pages/ConvertNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ConvertNode"></a>

# ConvertNode

This module is part of the TSL core and usually not used in app level code. It represents a convert operation during the shader generation process meaning it converts the data type of a node to a target data type.

<a id="Constructor"></a>

## Constructor

### new ConvertNode( node : Node, convertTo : string )

Constructs a new convert node.

**node**

The node which type should be converted.

**convertTo**

The target node type. Multiple types can be defined by separating them with a `|` sign.

<a id="Properties"></a>

## Properties

<a id="convertTo"></a>

### .convertTo : string

The target node type. Multiple types can be defined by separating them with a `|` sign.

<a id="node"></a>

### .node : Node

The node which type should be converted.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the implementation tries to infer the best matching type from the [ConvertNode#convertTo](#convertTo) property.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="Source"></a>

## Source

[src/nodes/utils/ConvertNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/ConvertNode.js)
