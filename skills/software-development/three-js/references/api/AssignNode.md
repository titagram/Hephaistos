> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AssignNode.html.md) · [API online](https://threejs.org/docs/pages/AssignNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="AssignNode"></a>

# AssignNode

These node represents an assign operation. Meaning a node is assigned to another node.

<a id="Constructor"></a>

## Constructor

### new AssignNode( targetNode : Node, sourceNode : Node )

Constructs a new assign node.

**targetNode**

The target node.

**sourceNode**

The source type.

<a id="Properties"></a>

## Properties

<a id="isAssignNode"></a>

### .isAssignNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="sourceNode"></a>

### .sourceNode : Node

The source node.

<a id="targetNode"></a>

### .targetNode : Node

The target node.

<a id="Methods"></a>

## Methods

<a id="isCacheable"></a>

### .isCacheable( builder : NodeBuilder ) : boolean

Assignments must not be cached in temporary variables.

**builder**

The current node builder.

**Overrides:** [Node#isCacheable](Node.md#isCacheable)

**Returns:** Always `false`.

<a id="needsSplitAssign"></a>

### .needsSplitAssign( builder : NodeBuilder ) : boolean

Whether a split is required when assigning source to target. This can happen when the component length of target and source data type does not match.

**builder**

The current node builder.

**Returns:** Whether a split is required when assigning source to target.

<a id="Source"></a>

## Source

[src/nodes/core/AssignNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/AssignNode.js)
