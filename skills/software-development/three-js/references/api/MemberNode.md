> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MemberNode.html.md) · [API online](https://threejs.org/docs/pages/MemberNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="MemberNode"></a>

# MemberNode

Base class for representing member access on an object-like node data structures.

<a id="Constructor"></a>

## Constructor

### new MemberNode( structNode : Node, property : string )

Constructs a member node.

**structNode**

The struct node.

**property**

The property name.

<a id="Properties"></a>

## Properties

<a id="isMemberNode"></a>

### .isMemberNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="property"></a>

### .property : Node

The property name.

<a id="structNode"></a>

### .structNode : Node

The struct node.

<a id="Methods"></a>

## Methods

<a id="getScope"></a>

### .getScope() : Node

Returns the scope of the struct so assignments to members mark the underlying value as mutable.

**Overrides:** [Node#getScope](Node.md#getScope)

**Returns:** The scope of the node.

<a id="Source"></a>

## Source

[src/nodes/utils/MemberNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/MemberNode.js)
