> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UniformArrayElementNode.html.md) · [API online](https://threejs.org/docs/pages/UniformArrayElementNode.html)

*Inheritance: EventDispatcher → Node → ArrayElementNode →*

<a id="UniformArrayElementNode"></a>

# UniformArrayElementNode

Represents the element access on uniform array nodes.

<a id="Constructor"></a>

## Constructor

### new UniformArrayElementNode( uniformArrayNode : UniformArrayNode, indexNode : IndexNode )

Constructs a new buffer node.

**uniformArrayNode**

The uniform array node to access.

**indexNode**

The index data that define the position of the accessed element in the array.

<a id="Properties"></a>

## Properties

<a id="isArrayBufferElementNode"></a>

### .isArrayBufferElementNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/nodes/accessors/UniformArrayNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/UniformArrayNode.js)
