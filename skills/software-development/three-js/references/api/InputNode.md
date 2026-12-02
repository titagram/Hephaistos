> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InputNode.html.md) · [API online](https://threejs.org/docs/pages/InputNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="InputNode"></a>

# InputNode

Base class for representing data input nodes.

<a id="Constructor"></a>

## Constructor

### new InputNode( value : any, nodeType : string )

Constructs a new input node.

**value**

The value of this node. This can be any JS primitive, functions, array buffers or even three.js objects (vector, matrices, colors).

**nodeType**

The node type. If no explicit type is defined, the node tries to derive the type from its value.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isInputNode"></a>

### .isInputNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="precision"></a>

### .precision : 'low' | 'medium' | 'high'

The precision of the value in the shader.

Default is `null`.

<a id="value"></a>

### .value : any

The value of this node. This can be any JS primitive, functions, array buffers or even three.js objects (vector, matrices, colors).

<a id="Methods"></a>

## Methods

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Returns the input type of the node which is by default the node type. Derived modules might overwrite this method and use a fixed type or compute one analytically.

A typical example for different input and node types are textures. The input type of a normal RGBA texture is `texture` whereas its node type is `vec4`.

**builder**

The current node builder.

**Returns:** The input type.

<a id="setPrecision"></a>

### .setPrecision( precision : 'low' | 'medium' | 'high' ) : InputNode

Sets the precision to the given value. The method can be overwritten in derived classes if the final precision must be computed analytically.

**precision**

The precision of the input value in the shader.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/core/InputNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/InputNode.js)
