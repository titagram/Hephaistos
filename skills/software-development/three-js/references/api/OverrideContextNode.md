> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OverrideContextNode.html.md) · [API online](https://threejs.org/docs/pages/OverrideContextNode.html)

*Inheritance: EventDispatcher → Node → ContextNode →*

<a id="OverrideContextNode"></a>

# OverrideContextNode

A specialized context node designed to override specific target nodes within a node sub-graph or flow. This allows replacing specific inputs (e.g., normal and position vectors) dynamically during compilation for a specific flow node, without having to reconstruct or duplicate the source nodes.

## Code Example

```js
// Method chaining example:
node.overrideNode( positionLocal, () => positionLocal.add( vec3( 1, 0, 0 ) ) );
// Context assignment example:
material.contextNode = overrideNode( positionLocal, () => positionLocal.add( vec3( 1, 0, 0 ) ) );
```

<a id="Constructor"></a>

## Constructor

### new OverrideContextNode( overrideNodes : Map.<Node, function()>, flowNode : Node | null, shaderStage : string )

Constructs a new override context node.

**overrideNodes**

A map mapping target nodes to their respective override callback functions.

**flowNode**

The node whose context should be modified.

Default is `null`.

**shaderStage**

The shader stage the overrides apply to, all stages by default.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isOverrideContextNode"></a>

### .isOverrideContextNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

## Static Properties

<a id="type"></a>

### .type : string (readonly)

Returns the type of the node.

<a id="Source"></a>

## Source

[src/nodes/core/OverrideContextNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/OverrideContextNode.js)
