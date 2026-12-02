> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ScreenNode.html.md) · [API online](https://threejs.org/docs/pages/ScreenNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ScreenNode"></a>

# ScreenNode

This node provides a collection of screen related metrics. Depending on [ScreenNode#scope](#scope), the nodes can represent resolution or viewport data as well as fragment or uv coordinates.

<a id="Constructor"></a>

## Constructor

### new ScreenNode( scope : 'coordinate' | 'viewport' | 'size' | 'uv' )

Constructs a new screen node.

**scope**

The node's scope.

<a id="Properties"></a>

## Properties

<a id="isViewportNode"></a>

### .isViewportNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="scope"></a>

### .scope : 'coordinate' | 'viewport' | 'size' | 'uv'

The node represents different metric depending on which scope is selected.

*   `ScreenNode.COORDINATE`: Window-relative coordinates of the current fragment according to WebGPU standards.
*   `ScreenNode.VIEWPORT`: The current viewport defined as a four-dimensional vector.
*   `ScreenNode.SIZE`: The dimensions of the current bound framebuffer.
*   `ScreenNode.UV`: Normalized coordinates.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType() : 'vec2' | 'vec4'

This method is overwritten since the node type depends on the selected scope.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="update"></a>

### .update( frame : NodeFrame )

`ScreenNode` implements [Node#update](Node.md#update) to retrieve viewport and size information from the current renderer.

**frame**

A reference to the current node frame.

**Overrides:** [Node#update](Node.md#update)

<a id="Source"></a>

## Source

[src/nodes/display/ScreenNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ScreenNode.js)
