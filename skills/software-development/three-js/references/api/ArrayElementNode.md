> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ArrayElementNode.html.md) · [API online](https://threejs.org/docs/pages/ArrayElementNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ArrayElementNode"></a>

# ArrayElementNode

Base class for representing element access on an array-like node data structures.

<a id="Constructor"></a>

## Constructor

### new ArrayElementNode( node : Node, indexNode : Node )

Constructs an array element node.

**node**

The array-like node.

**indexNode**

The index node that defines the element access.

<a id="Properties"></a>

## Properties

<a id="indexNode"></a>

### .indexNode : Node

The index node that defines the element access.

<a id="isArrayElementNode"></a>

### .isArrayElementNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : Node

The array-like node.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the array-like node.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

This method is overwritten since the member type is inferred from the array-like node.

**builder**

The current node builder.

**name**

The member name.

**Overrides:** [Node#getMemberType](Node.md#getMemberType)

**Returns:** The member type.

<a id="getScope"></a>

### .getScope() : Node

Returns the scope of the array-like node so assignments to elements mark the underlying value as mutable.

**Overrides:** [Node#getScope](Node.md#getScope)

**Returns:** The scope of the node.

<a id="Source"></a>

## Source

[src/nodes/utils/ArrayElementNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/ArrayElementNode.js)
