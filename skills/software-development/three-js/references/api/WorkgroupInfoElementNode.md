> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WorkgroupInfoElementNode.html.md) · [API online](https://threejs.org/docs/pages/WorkgroupInfoElementNode.html)

*Inheritance: EventDispatcher → Node → ArrayElementNode →*

<a id="WorkgroupInfoElementNode"></a>

# WorkgroupInfoElementNode

Represents an element of a 'workgroup' scoped buffer.

<a id="Constructor"></a>

## Constructor

### new WorkgroupInfoElementNode( workgroupInfoNode : Node, indexNode : Node )

Constructs a new workgroup info element node.

**workgroupInfoNode**

The workgroup info node.

**indexNode**

The index node that defines the element access.

<a id="Properties"></a>

## Properties

<a id="isWorkgroupInfoElementNode"></a>

### .isWorkgroupInfoElementNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/WorkgroupInfoNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/WorkgroupInfoNode.js)
