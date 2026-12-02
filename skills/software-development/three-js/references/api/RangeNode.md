> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RangeNode.html.md) · [API online](https://threejs.org/docs/pages/RangeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="RangeNode"></a>

# RangeNode

`RangeNode` generates random per-instance values in a defined range. An exemplary use case for this utility node is to generate random per-instance colors:

## Code Example

```js
const material = new MeshBasicNodeMaterial();
material.colorNode = range( new Color( 0x000000 ), new Color( 0xFFFFFF ) );
const mesh = new InstancedMesh( geometry, material, count );
```

<a id="Constructor"></a>

## Constructor

### new RangeNode( minNode : Node.<any>, maxNode : Node.<any> )

Constructs a new range node.

**minNode**

A node defining the lower bound of the range.

Default is `float()`.

**maxNode**

A node defining the upper bound of the range.

Default is `float()`.

<a id="Properties"></a>

## Properties

<a id="maxNode"></a>

### .maxNode : Node.<any>

A node defining the upper bound of the range.

Default is `float()`.

<a id="minNode"></a>

### .minNode : Node.<any>

A node defining the lower bound of the range.

Default is `float()`.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from range definition.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getConstNode"></a>

### .getConstNode( node : Node ) : Node

Returns a constant node from the given node by traversing it.

**node**

The node to traverse.

**Returns:** The constant node, if found.

<a id="getVectorLength"></a>

### .getVectorLength( builder : NodeBuilder ) : number

Returns the vector length which is computed based on the range definition.

**builder**

The current node builder.

**Returns:** The vector length.

<a id="Source"></a>

## Source

[src/nodes/geometry/RangeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/geometry/RangeNode.js)
