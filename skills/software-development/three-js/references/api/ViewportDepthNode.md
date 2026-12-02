> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ViewportDepthNode.html.md) · [API online](https://threejs.org/docs/pages/ViewportDepthNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ViewportDepthNode"></a>

# ViewportDepthNode

This node offers a collection of features in context of the depth logic in the fragment shader. Depending on [ViewportDepthNode#scope](#scope), it can be used to define a depth value for the current fragment or for depth evaluation purposes.

<a id="Constructor"></a>

## Constructor

### new ViewportDepthNode( scope : 'depth' | 'depthBase' | 'linearDepth', valueNode : Node )

Constructs a new viewport depth node.

**scope**

The node's scope.

**valueNode**

The value node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isViewportDepthNode"></a>

### .isViewportDepthNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="scope"></a>

### .scope : 'depth' | 'depthBase' | 'linearDepth'

The node behaves differently depending on which scope is selected.

*   `ViewportDepthNode.DEPTH_BASE`: Allows to define a value for the current fragment's depth.
*   `ViewportDepthNode.DEPTH`: Represents the depth value for the current fragment (`valueNode` is ignored).
*   `ViewportDepthNode.LINEAR_DEPTH`: Represents the linear (orthographic) depth value of the current fragment. If a `valueNode` is set, the scope can be used to convert perspective depth data to linear data.

<a id="valueNode"></a>

### .valueNode : Node

Can be used to define a custom depth value. The property is ignored in the `ViewportDepthNode.DEPTH` scope.

Default is `null`.

<a id="Source"></a>

## Source

[src/nodes/display/ViewportDepthNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ViewportDepthNode.js)
