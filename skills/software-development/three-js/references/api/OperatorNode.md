> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OperatorNode.html.md) · [API online](https://threejs.org/docs/pages/OperatorNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="OperatorNode"></a>

# OperatorNode

This node represents basic mathematical and logical operations like addition, subtraction or comparisons (e.g. `equal()`).

<a id="Constructor"></a>

## Constructor

### new OperatorNode( op : string, aNode : Node, bNode : Node, …params : Node )

Constructs a new operator node.

**op**

The operator.

**aNode**

The first input.

**bNode**

The second input.

**params**

Additional input parameters.

<a id="Properties"></a>

## Properties

<a id="aNode"></a>

### .aNode : Node

The first input.

<a id="bNode"></a>

### .bNode : Node

The second input.

<a id="isOperatorNode"></a>

### .isOperatorNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="op"></a>

### .op : string

The operator.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder, output : string ) : string

This method is overwritten since the node type is inferred from the operator and the input node types.

**builder**

The current node builder.

**output**

The output type.

Default is `null`.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getOperatorMethod"></a>

### .getOperatorMethod( builder : NodeBuilder, output : string ) : string

Returns the operator method name.

**builder**

The current node builder.

**output**

The output type.

**Returns:** The operator method name.

<a id="Source"></a>

## Source

[src/nodes/math/OperatorNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/OperatorNode.js)
