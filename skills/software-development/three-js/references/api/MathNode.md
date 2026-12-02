> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MathNode.html.md) · [API online](https://threejs.org/docs/pages/MathNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="MathNode"></a>

# MathNode

This node represents a variety of mathematical methods available in shaders. They are divided into three categories:

*   Methods with one input like `sin`, `cos` or `normalize`.
*   Methods with two inputs like `dot`, `cross` or `pow`.
*   Methods with three inputs like `mix`, `clamp` or `smoothstep`.

<a id="Constructor"></a>

## Constructor

### new MathNode( method : string, aNode : Node, bNode : Node, cNode : Node )

Constructs a new math node.

**method**

The method name.

**aNode**

The first input.

**bNode**

The second input.

Default is `null`.

**cNode**

The third input.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="aNode"></a>

### .aNode : Node

The first input.

<a id="bNode"></a>

### .bNode : Node

The second input.

Default is `null`.

<a id="cNode"></a>

### .cNode : Node

The third input.

Default is `null`.

<a id="isMathNode"></a>

### .isMathNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="method"></a>

### .method : string

The method name.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

The selected method as well as the input type determine the node type of this node.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

The input type is inferred from the node types of the input nodes.

**builder**

The current node builder.

**Returns:** The input type.

<a id="Source"></a>

## Source

[src/nodes/math/MathNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/MathNode.js)
