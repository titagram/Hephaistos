> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ExpressionNode.html.md) · [API online](https://threejs.org/docs/pages/ExpressionNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ExpressionNode"></a>

# ExpressionNode

This class can be used to implement basic expressions in shader code. Basic examples for that are `return`, `continue` or `discard` statements.

<a id="Constructor"></a>

## Constructor

### new ExpressionNode( snippet : string, nodeType : string )

Constructs a new expression node.

**snippet**

The native code snippet.

Default is `''`.

**nodeType**

The node type.

Default is `'void'`.

<a id="Properties"></a>

## Properties

<a id="snippet"></a>

### .snippet : string

The native code snippet.

Default is `''`.

<a id="Source"></a>

## Source

[src/nodes/code/ExpressionNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/code/ExpressionNode.js)
