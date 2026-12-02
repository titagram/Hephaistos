> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ContextNode.html.md) · [API online](https://threejs.org/docs/pages/ContextNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ContextNode"></a>

# ContextNode

This node can be used as a context management component for another node. [NodeBuilder](NodeBuilder.md) performs its node building process in a specific context and this node allows the modify the context. A typical use case is to overwrite `getUV()` e.g.:

## Code Example

```js
node.context( { getUV: () => customCoord } );
\// or
material.contextNode = context( { getUV: () => customCoord } );
\// or
renderer.contextNode = context( { getUV: () => customCoord } );
\// or
scenePass.contextNode = context( { getUV: () => customCoord } );
```

<a id="Constructor"></a>

## Constructor

### new ContextNode( node : Node, value : Object )

Constructs a new context node.

**node**

The node whose context should be modified.

Default is `null`.

**value**

The modified context data.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="isContextNode"></a>

### .isContextNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : Node

The node whose context should be modified.

<a id="value"></a>

### .value : Object

The modified context data.

Default is `{}`.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten to ensure it returns the type of [ContextNode#node](#node).

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getFlowContextData"></a>

### .getFlowContextData() : Object

Gathers the context data from all parent context nodes.

**Returns:** The gathered context data.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

This method is overwritten to ensure it returns the member type of [ContextNode#node](#node).

**builder**

The current node builder.

**name**

The member name.

**Overrides:** [Node#getMemberType](Node.md#getMemberType)

**Returns:** The member type.

<a id="getScope"></a>

### .getScope() : Node

This method is overwritten to ensure it returns the reference to [ContextNode#node](#node).

**Overrides:** [Node#getScope](Node.md#getScope)

**Returns:** A reference to [ContextNode#node](#node).

<a id="Source"></a>

## Source

[src/nodes/core/ContextNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/ContextNode.js)
