> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AtomicFunctionNode.html.md) · [API online](https://threejs.org/docs/pages/AtomicFunctionNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="AtomicFunctionNode"></a>

# AtomicFunctionNode

`AtomicFunctionNode` represents any function that can operate on atomic variable types within a shader. In an atomic function, any modification to an atomic variable will occur as an indivisible step with a defined order relative to other modifications. Accordingly, even if multiple atomic functions are modifying an atomic variable at once atomic operations will not interfere with each other.

This node can only be used with a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new AtomicFunctionNode( method : string, pointerNode : Node, valueNode : Node )

Constructs a new atomic function node.

**method**

The signature of the atomic function to construct.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="Properties"></a>

## Properties

<a id="method"></a>

### .method : string

The signature of the atomic function to construct.

<a id="parents"></a>

### .parents : boolean

Creates a list of the parents for this node for detecting if the node needs to return a value.

Default is `true`.

**Overrides:** [Node#parents](Node.md#parents)

<a id="pointerNode"></a>

### .pointerNode : Node

An atomic variable or element of an atomic buffer.

<a id="valueNode"></a>

### .valueNode : Node

A value that modifies the atomic variable.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Overwritten since the node type is inferred from the input type.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return the type of the pointer node.

**builder**

The current node builder.

**Returns:** The input type.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/AtomicFunctionNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/AtomicFunctionNode.js)
