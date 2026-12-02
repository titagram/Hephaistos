> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FlipNode.html.md) · [API online](https://threejs.org/docs/pages/FlipNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="FlipNode"></a>

# FlipNode

This module is part of the TSL core and usually not used in app level code. It represents a flip operation during the shader generation process meaning it flips normalized values with the following formula:

```js
x = 1 - x;
```

`FlipNode` is internally used to implement any `flipXYZW()`, `flipRGBA()` and `flipSTPQ()` method invocations on node objects. For example:

```js
uvNode = uvNode.flipY();
```

<a id="Constructor"></a>

## Constructor

### new FlipNode( sourceNode : Node, components : string )

Constructs a new flip node.

**sourceNode**

The node which component(s) should be flipped.

**components**

The components that should be flipped e.g. `'x'` or `'xy'`.

<a id="Properties"></a>

## Properties

<a id="components"></a>

### .components : string

The components that should be flipped e.g. `'x'` or `'xy'`.

<a id="sourceNode"></a>

### .sourceNode : Node

The node which component(s) should be flipped.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the source node.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="Source"></a>

## Source

[src/nodes/utils/FlipNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/FlipNode.js)
