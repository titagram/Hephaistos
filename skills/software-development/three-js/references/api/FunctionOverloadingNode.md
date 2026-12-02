> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FunctionOverloadingNode.html.md) · [API online](https://threejs.org/docs/pages/FunctionOverloadingNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="FunctionOverloadingNode"></a>

# FunctionOverloadingNode

This class allows to define multiple overloaded versions of the same function. Depending on the parameters of the function call, the node picks the best-fit overloaded version.

<a id="Constructor"></a>

## Constructor

### new FunctionOverloadingNode( functionNodes : Array.<function()>, …parametersNodes : Node )

Constructs a new function overloading node.

**functionNodes**

Array of `Fn` function definitions.

**parametersNodes**

A list of parameter nodes.

<a id="Properties"></a>

## Properties

<a id="functionNodes"></a>

### .functionNodes : Array.<function()>

Array of `Fn` function definitions.

<a id="global"></a>

### .global : boolean

This node is marked as global.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="parametersNodes"></a>

### .parametersNodes : Array.<Node>

A list of parameter nodes.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the function's return type.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getCandidateFn"></a>

### .getCandidateFn( builder : NodeBuilder ) : FunctionNode

Returns the candidate function for the current parameters.

**builder**

The current node builder.

**Returns:** The candidate function.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node

Sets up the node for the current parameters.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The setup node.

<a id="Source"></a>

## Source

[src/nodes/utils/FunctionOverloadingNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/FunctionOverloadingNode.js)
