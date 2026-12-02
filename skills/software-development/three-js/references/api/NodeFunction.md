> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeFunction.html.md) · [API online](https://threejs.org/docs/pages/NodeFunction.html)

<a id="NodeFunction"></a>

# NodeFunction

Base class for node functions. A derived module must be implemented for each supported native shader language. Similar to other `Node*` modules, this class is only relevant during the building process and not used in user-level code.

<a id="Constructor"></a>

## Constructor

### new NodeFunction( type : string, inputs : Array.<NodeFunctionInput>, name : string, precision : string )

Constructs a new node function.

**type**

The node type. This type is the return type of the node function.

**inputs**

The function's inputs.

**name**

The function's name.

Default is `''`.

**precision**

The precision qualifier.

Default is `''`.

<a id="Properties"></a>

## Properties

<a id="inputs"></a>

### .inputs : Array.<NodeFunctionInput>

The function's inputs.

<a id="name"></a>

### .name : string

The name of the uniform.

Default is `''`.

<a id="precision"></a>

### .precision : string

The precision qualifier.

Default is `''`.

<a id="type"></a>

### .type : string

The node type. This type is the return type of the node function.

<a id="Methods"></a>

## Methods

<a id="getCode"></a>

### .getCode( name : string ) : string (abstract)

This method returns the native code of the node function.

**name**

The function's name.

**Returns:** A shader code.

<a id="Source"></a>

## Source

[src/nodes/core/NodeFunction.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeFunction.js)
