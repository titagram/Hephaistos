> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IsolateNode.html.md) · [API online](https://threejs.org/docs/pages/IsolateNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="IsolateNode"></a>

# IsolateNode

This node can be used as a cache management component for another node. Caching is in general used by default in [NodeBuilder](NodeBuilder.md) but this node allows the usage of a shared parent cache during the build process.

<a id="Constructor"></a>

## Constructor

### new IsolateNode( node : Node, parent : boolean )

Constructs a new cache node.

**node**

The node that should be cached.

**parent**

Whether this node refers to a shared parent cache or not.

Default is `true`.

<a id="Properties"></a>

## Properties

<a id="isIsolateNode"></a>

### .isIsolateNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : Node

The node that should be cached.

<a id="parent"></a>

### .parent : boolean

Whether this node refers to a shared parent cache or not.

Default is `true`.

<a id="Source"></a>

## Source

[src/nodes/core/IsolateNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/IsolateNode.js)
