> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BuiltinNode.html.md) · [API online](https://threejs.org/docs/pages/BuiltinNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="BuiltinNode"></a>

# BuiltinNode

The node allows to set values for built-in shader variables. That is required for features like hardware-accelerated vertex clipping.

<a id="Constructor"></a>

## Constructor

### new BuiltinNode( name : string )

Constructs a new builtin node.

**name**

The name of the built-in shader variable.

<a id="Properties"></a>

## Properties

<a id="isBuiltinNode"></a>

### .isBuiltinNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the built-in shader variable.

**Overrides:** [Node#name](Node.md#name)

<a id="Methods"></a>

## Methods

<a id="generate"></a>

### .generate( builder : NodeBuilder ) : string

Generates the code snippet of the builtin node.

**builder**

The current node builder.

**Overrides:** [Node#generate](Node.md#generate)

**Returns:** The generated code snippet.

<a id="Source"></a>

## Source

[src/nodes/accessors/BuiltinNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/BuiltinNode.js)
