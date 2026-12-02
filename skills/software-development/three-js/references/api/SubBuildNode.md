> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SubBuildNode.html.md) · [API online](https://threejs.org/docs/pages/SubBuildNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SubBuildNode"></a>

# SubBuildNode

This node is used to build a sub-build in the node system.

<a id="Constructor"></a>

## Constructor

### new SubBuildNode( node : Node, name : string, nodeType : string )

**node**

The node to be built in the sub-build.

**name**

The name of the sub-build.

**nodeType**

The type of the node, if known.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isSubBuildNode"></a>

### .isSubBuildNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the sub-build.

**Overrides:** [Node#name](Node.md#name)

<a id="node"></a>

### .node : Node

The node to be built in the sub-build.

<a id="Source"></a>

## Source

[src/nodes/core/SubBuildNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/SubBuildNode.js)
