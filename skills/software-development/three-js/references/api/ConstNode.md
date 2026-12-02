> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ConstNode.html.md) · [API online](https://threejs.org/docs/pages/ConstNode.html)

*Inheritance: EventDispatcher → Node → InputNode →*

<a id="ConstNode"></a>

# ConstNode

Class for representing a constant value in the shader.

<a id="Constructor"></a>

## Constructor

### new ConstNode( value : any, nodeType : string )

Constructs a new input node.

**value**

The value of this node. Usually a JS primitive or three.js object (vector, matrix, color).

**nodeType**

The node type. If no explicit type is defined, the node tries to derive the type from its value.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isConstNode"></a>

### .isConstNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="isWeak"></a>

### .isWeak : boolean

Whether this constant is an implicit number whose type can adapt to other operands.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="generateConst"></a>

### .generateConst( builder : NodeBuilder ) : string

Generates the shader string of the value with the current node builder.

**builder**

The current node builder.

**Returns:** The generated value as a shader string.

<a id="Source"></a>

## Source

[src/nodes/core/ConstNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/ConstNode.js)
