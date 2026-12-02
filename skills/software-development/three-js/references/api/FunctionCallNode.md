> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FunctionCallNode.html.md) · [API online](https://threejs.org/docs/pages/FunctionCallNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="FunctionCallNode"></a>

# FunctionCallNode

This module represents the call of a [FunctionNode](FunctionNode.md). Developers are usually not confronted with this module since they use the predefined TSL syntax `wgslFn` and `glslFn` which encapsulate this logic.

<a id="Constructor"></a>

## Constructor

### new FunctionCallNode( functionNode : FunctionNode, parameters : Object.<string, Node> )

Constructs a new function call node.

**functionNode**

The function node.

Default is `null`.

**parameters**

The parameters for the function call.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="functionNode"></a>

### .functionNode : FunctionNode

The function node.

Default is `null`.

<a id="parameters"></a>

### .parameters : Object.<string, Node>

The parameters of the function call.

Default is `{}`.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Returns the type of this function call node.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The type of this node.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Returns the function node of this function call node.

**builder**

The current node builder.

**name**

The name of the member.

**Overrides:** [Node#getMemberType](Node.md#getMemberType)

**Returns:** The type of the member.

<a id="getParameters"></a>

### .getParameters() : Object.<string, Node>

Returns the parameters of the function call node.

**Returns:** The parameters of this node.

<a id="setParameters"></a>

### .setParameters( parameters : Object.<string, Node> ) : FunctionCallNode

Sets the parameters of the function call node.

**parameters**

The parameters to set.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/code/FunctionCallNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/code/FunctionCallNode.js)
