> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ParameterNode.html.md) · [API online](https://threejs.org/docs/pages/ParameterNode.html)

*Inheritance: EventDispatcher → Node → PropertyNode →*

<a id="ParameterNode"></a>

# ParameterNode

Special version of [PropertyNode](PropertyNode.md) which is used for parameters.

<a id="Constructor"></a>

## Constructor

### new ParameterNode( nodeType : string, name : string )

Constructs a new parameter node.

**nodeType**

The type of the node.

**name**

The name of the parameter in the shader.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isParameterNode"></a>

### .isParameterNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Gets the type of a member variable in the parameter node.

**builder**

The node builder.

**name**

The name of the member variable.

**Overrides:** [PropertyNode#getMemberType](https://threejs.org/docs/pages/PropertyNode.html#getMemberType)

<a id="Source"></a>

## Source

[src/nodes/core/ParameterNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/ParameterNode.js)
