> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IndexNode.html.md) · [API online](https://threejs.org/docs/pages/IndexNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="IndexNode"></a>

# IndexNode

This class represents shader indices of different types. The following predefined node objects cover frequent use cases:

*   `vertexIndex`: The index of a vertex within a mesh.
*   `instanceIndex`: The index of either a mesh instance or an invocation of a compute shader.
*   `drawIndex`: The index of a draw call.
*   `invocationLocalIndex`: The index of a compute invocation within the scope of a workgroup.
*   `invocationSubgroupIndex`: The index of a compute invocation within the scope of a subgroup.
*   `subgroupIndex`: The index of a compute invocation's subgroup within its workgroup.

<a id="Constructor"></a>

## Constructor

### new IndexNode( scope : 'vertex' | 'instance' | 'subgroup' | 'invocationLocal' | 'invocationSubgroup' | 'draw' )

Constructs a new index node.

**scope**

The scope of the index node.

<a id="Properties"></a>

## Properties

<a id="isIndexNode"></a>

### .isIndexNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="scope"></a>

### .scope : string

The scope of the index node.

<a id="Source"></a>

## Source

[src/nodes/core/IndexNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/IndexNode.js)
