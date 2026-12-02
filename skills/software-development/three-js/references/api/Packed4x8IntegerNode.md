> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Packed4x8IntegerNode.html.md) · [API online](https://threejs.org/docs/pages/Packed4x8IntegerNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="Packed4x8IntegerNode"></a>

# Packed4x8IntegerNode

Represents one of the built-in functions of WGSL's `packed_4x8_integer_dot_product` language extension. If the extension is not available, the node falls back to an emulation with plain integer bit operations.

<a id="Constructor"></a>

## Constructor

### new Packed4x8IntegerNode( method : string, aNode : Node, bNode : Node )

Constructs a packed 4x8 integer function node.

**method**

The WGSL built-in function name.

**aNode**

The first argument.

**bNode**

The optional second argument.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="aNode"></a>

### .aNode : Node

The first argument.

<a id="bNode"></a>

### .bNode : Node

The optional second argument.

<a id="isPacked4x8IntegerNode"></a>

### .isPacked4x8IntegerNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="method"></a>

### .method : string

The WGSL built-in function name.

<a id="Source"></a>

## Source

[src/nodes/math/Packed4x8IntegerNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/Packed4x8IntegerNode.js)
