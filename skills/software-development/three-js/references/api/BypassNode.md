> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BypassNode.html.md) · [API online](https://threejs.org/docs/pages/BypassNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="BypassNode"></a>

# BypassNode

The class generates the code of a given node but returns another node in the output. This can be used to call a method or node that does not return a value, i.e. type `void` on an input where returning a value is required. Example:

## Code Example

```js
material.colorNode = myColor.bypass( runVoidFn() )
```

<a id="Constructor"></a>

## Constructor

### new BypassNode( outputNode : Node, callNode : Node )

Constructs a new bypass node.

**outputNode**

The output node.

**callNode**

The call node.

<a id="Properties"></a>

## Properties

<a id="callNode"></a>

### .callNode : Node

The call node.

<a id="isBypassNode"></a>

### .isBypassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="outputNode"></a>

### .outputNode : Node

The output node.

<a id="Source"></a>

## Source

[src/nodes/core/BypassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/BypassNode.js)
