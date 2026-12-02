> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ViewportSharedTextureNode.html.md) · [API online](https://threejs.org/docs/pages/ViewportSharedTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode → ViewportTextureNode →*

<a id="ViewportSharedTextureNode"></a>

# ViewportSharedTextureNode

`ViewportTextureNode` creates an internal texture for each node instance. This module shares a texture across all instances of `ViewportSharedTextureNode`. It should be the first choice when using data of the default/screen framebuffer for performance reasons.

<a id="Constructor"></a>

## Constructor

### new ViewportSharedTextureNode( uvNode : Node, levelNode : Node )

Constructs a new viewport shared texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="getTextureForReference"></a>

### .getTextureForReference() : FramebufferTexture

Overwritten so the method always returns the unique shared framebuffer texture.

**Overrides:** [ViewportTextureNode#getTextureForReference](ViewportTextureNode.md#getTextureForReference)

**Returns:** The shared framebuffer texture.

<a id="Source"></a>

## Source

[src/nodes/display/ViewportSharedTextureNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ViewportSharedTextureNode.js)
