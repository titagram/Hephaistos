> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ClippingNode.html.md) · [API online](https://threejs.org/docs/pages/ClippingNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ClippingNode"></a>

# ClippingNode

This node is used in [NodeMaterial](NodeMaterial.md) to setup the clipping which can happen hardware-accelerated (if supported) and optionally use alpha-to-coverage for anti-aliasing clipped edges.

<a id="Constructor"></a>

## Constructor

### new ClippingNode( scope : 'default' | 'hardware' | 'alphaToCoverage' )

Constructs a new clipping node.

**scope**

The node's scope. Similar to other nodes, the selected scope influences the behavior of the node and what type of code is generated.

Default is `'default'`.

<a id="Properties"></a>

## Properties

<a id="scope"></a>

### .scope : 'default' | 'hardware' | 'alphaToCoverage'

The node's scope. Similar to other nodes, the selected scope influences the behavior of the node and what type of code is generated.

<a id="Methods"></a>

## Methods

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node

Setups the node depending on the selected scope.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The result node.

<a id="setupAlphaToCoverage"></a>

### .setupAlphaToCoverage( intersectionPlanes : Array.<Vector4>, unionPlanes : Array.<Vector4> ) : Node

Setups alpha to coverage.

**intersectionPlanes**

The intersection planes.

**unionPlanes**

The union planes.

**Returns:** The result node.

<a id="setupDefault"></a>

### .setupDefault( intersectionPlanes : Array.<Vector4>, unionPlanes : Array.<Vector4> ) : Node

Setups the default clipping.

**intersectionPlanes**

The intersection planes.

**unionPlanes**

The union planes.

**Returns:** The result node.

<a id="setupHardwareClipping"></a>

### .setupHardwareClipping( unionPlanes : Array.<Vector4>, builder : NodeBuilder ) : Node

Setups hardware clipping.

**unionPlanes**

The union planes.

**builder**

The current node builder.

**Returns:** The result node.

<a id="Source"></a>

## Source

[src/nodes/accessors/ClippingNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/ClippingNode.js)
