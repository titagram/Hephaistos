> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SetNode.html.md) · [API online](https://threejs.org/docs/pages/SetNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SetNode"></a>

# SetNode

This module is part of the TSL core and usually not used in app level code. `SetNode` represents a set operation which means it is used to implement any `setXYZW()`, `setRGBA()` and `setSTPQ()` method invocations on node objects. For example:

## Code Example

```js
materialLine.colorNode = color( 0, 0, 0 ).setR( float( 1 ) );
```

<a id="Constructor"></a>

## Constructor

### new SetNode( sourceNode : Node, components : string, targetNode : Node )

Constructs a new set node.

**sourceNode**

The node that should be updated.

**components**

The components that should be updated.

**targetNode**

The value node.

<a id="Properties"></a>

## Properties

<a id="components"></a>

### .components : string

The components that should be updated.

<a id="sourceNode"></a>

### .sourceNode : Node

The node that should be updated.

<a id="targetNode"></a>

### .targetNode : Node

The value node.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from [SetNode#sourceNode](#sourceNode).

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="Source"></a>

## Source

[src/nodes/utils/SetNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/SetNode.js)
