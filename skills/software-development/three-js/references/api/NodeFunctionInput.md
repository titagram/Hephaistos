> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeFunctionInput.html.md) · [API online](https://threejs.org/docs/pages/NodeFunctionInput.html)

<a id="NodeFunctionInput"></a>

# NodeFunctionInput

Describes the input of a [NodeFunction](NodeFunction.md).

<a id="Constructor"></a>

## Constructor

### new NodeFunctionInput( type : string, name : string, count : number, qualifier : 'in' | 'out' | 'inout', isConst : boolean )

Constructs a new node function input.

**type**

The input type.

**name**

The input name.

**count**

If the input is an Array, count will be the length.

Default is `null`.

**qualifier**

The parameter qualifier (only relevant for GLSL).

Default is `''`.

**isConst**

Whether the input uses a const qualifier or not (only relevant for GLSL).

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="count"></a>

### .count : number

If the input is an Array, count will be the length.

Default is `null`.

<a id="isConst"></a>

### .isConst : boolean

Whether the input uses a const qualifier or not (only relevant for GLSL).

Default is `false`.

<a id="name"></a>

### .name : string

The input name.

<a id="qualifier"></a>

### .qualifier : 'in' | 'out' | 'inout'

The parameter qualifier (only relevant for GLSL).

Default is `''`.

<a id="type"></a>

### .type : string

The input type.

<a id="Source"></a>

## Source

[src/nodes/core/NodeFunctionInput.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeFunctionInput.js)
