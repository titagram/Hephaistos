> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OutputStructNode.html.md) · [API online](https://threejs.org/docs/pages/OutputStructNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="OutputStructNode"></a>

# OutputStructNode

This node can be used to define multiple outputs in a shader programs.

<a id="Constructor"></a>

## Constructor

### new OutputStructNode( …members : Node )

Constructs a new output struct node. The constructor can be invoked with an arbitrary number of nodes representing the members.

**members**

A parameter list of nodes.

<a id="Properties"></a>

## Properties

<a id="isOutputStructNode"></a>

### .isOutputStructNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="members"></a>

### .members : Array.<Node>

An array of nodes which defines the output.

<a id="Source"></a>

## Source

[src/nodes/core/OutputStructNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/OutputStructNode.js)
