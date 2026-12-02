> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeCode.html.md) · [API online](https://threejs.org/docs/pages/NodeCode.html)

<a id="NodeCode"></a>

# NodeCode

[NodeBuilder](NodeBuilder.md) is going to create instances of this class during the build process of nodes. They represent user-defined, native shader code portions that are going to be injected by the builder. A dictionary of node codes is maintained in [NodeBuilder#codes](NodeBuilder.md#codes) for this purpose.

<a id="Constructor"></a>

## Constructor

### new NodeCode( name : string, type : string, code : string )

Constructs a new code node.

**name**

The name of the code.

**type**

The node type.

**code**

The native shader code.

Default is `''`.

<a id="Properties"></a>

## Properties

<a id="code"></a>

### .code : string

The native shader code.

Default is `''`.

<a id="name"></a>

### .name : string

The name of the code.

<a id="type"></a>

### .type : string

The node type.

<a id="Source"></a>

## Source

[src/nodes/core/NodeCode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeCode.js)
