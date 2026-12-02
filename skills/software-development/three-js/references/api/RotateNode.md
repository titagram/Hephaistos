> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RotateNode.html.md) · [API online](https://threejs.org/docs/pages/RotateNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="RotateNode"></a>

# RotateNode

Applies a rotation to the given position node.

<a id="Constructor"></a>

## Constructor

### new RotateNode( positionNode : Node, rotationNode : Node, order : string )

Constructs a new rotate node.

**positionNode**

The position node.

**rotationNode**

Represents the rotation that is applied to the position node. Depending on whether the position data are 2D or 3D, the rotation is expressed a single float value or an Euler value.

**order**

The Euler rotation order. Only used for 3D rotation.

Default is `'XYZ'`.

<a id="Properties"></a>

## Properties

<a id="positionNode"></a>

### .positionNode : Node

The position node.

<a id="rotationNode"></a>

### .rotationNode : Node

Represents the rotation that is applied to the position node. Depending on whether the position data are 2D or 3D, the rotation is expressed a single float value or an Euler value.

<a id="Methods"></a>

## Methods

<a id="customCacheKey"></a>

### .customCacheKey() : number

Overwrites the default `customCacheKey()` implementation by including the Euler order into the cache key.

**Overrides:** [Node#customCacheKey](Node.md#customCacheKey)

**Returns:** The hash.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

The type of the [RotateNode#positionNode](#positionNode) defines the node's type.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node's type.

<a id="getOrder"></a>

### .getOrder() : string

Gets the Euler rotation order.

**Returns:** The Euler rotation order.

<a id="setOrder"></a>

### .setOrder( value : string ) : RotateNode

Sets the Euler rotation order.

**value**

The Euler rotation order.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/utils/RotateNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/RotateNode.js)
