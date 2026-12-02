> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BitcountNode.html.md) · [API online](https://threejs.org/docs/pages/BitcountNode.html)

*Inheritance: EventDispatcher → Node → MathNode →*

<a id="BitcountNode"></a>

# BitcountNode

This node represents an operation that counts the bits of a piece of shader data.

<a id="Constructor"></a>

## Constructor

### new BitcountNode( method : 'countTrailingZeros' | 'countLeadingZeros' | 'countOneBits', aNode : Node )

Constructs a new math node.

**method**

The method name.

**aNode**

The first input.

<a id="Properties"></a>

## Properties

<a id="isBitcountNode"></a>

### .isBitcountNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/nodes/math/BitcountNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/math/BitcountNode.js)
