> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TempNode.html.md) · [API online](https://threejs.org/docs/pages/TempNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="TempNode"></a>

# TempNode

This module uses cache management to create temporary variables if the node is used more than once to prevent duplicate calculations.

The class acts as a base class for many other nodes types.

<a id="Constructor"></a>

## Constructor

### new TempNode( nodeType : string )

Constructs a temp node.

**nodeType**

The node type.

Default is `null`.

**Deprecated:** Extend Node instead.

<a id="Properties"></a>

## Properties

<a id="isTempNode"></a>

### .isTempNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="hasDependencies"></a>

### .hasDependencies( builder : NodeBuilder ) : boolean

Whether this node is used more than once in context of other nodes.

**builder**

The node builder.

**Returns:** A flag that indicates if there is more than one dependency to other nodes.

<a id="Source"></a>

## Source

[src/nodes/core/TempNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/TempNode.js)
