> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SplitNode.html.md) · [API online](https://threejs.org/docs/pages/SplitNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SplitNode"></a>

# SplitNode

This module is part of the TSL core and usually not used in app level code. `SplitNode` represents a property access operation which means it is used to implement any `.xyzw`, `.rgba` and `stpq` usage on node objects. For example:

## Code Example

```js
const redValue = color.r;
```

<a id="Constructor"></a>

## Constructor

### new SplitNode( node : Node, components : string )

Constructs a new split node.

**node**

The node that should be accessed.

**components**

The components that should be accessed.

Default is `'x'`.

<a id="Properties"></a>

## Properties

<a id="components"></a>

### .components : string

The components that should be accessed.

<a id="isSplitNode"></a>

### .isSplitNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : Node

The node that should be accessed.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from requested components.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getComponentType"></a>

### .getComponentType( builder : NodeBuilder ) : string

Returns the component type of the node's type.

**builder**

The current node builder.

**Returns:** The component type.

<a id="getScope"></a>

### .getScope() : Node

Returns the scope of the node.

**Overrides:** [Node#getScope](Node.md#getScope)

**Returns:** The scope of the node.

<a id="getVectorLength"></a>

### .getVectorLength() : number

Returns the vector length which is computed based on the requested components.

**Returns:** The vector length.

<a id="Source"></a>

## Source

[src/nodes/utils/SplitNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/SplitNode.js)
