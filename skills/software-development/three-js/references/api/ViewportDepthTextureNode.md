> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ViewportDepthTextureNode.html.md) · [API online](https://threejs.org/docs/pages/ViewportDepthTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode → ViewportTextureNode →*

<a id="ViewportDepthTextureNode"></a>

# ViewportDepthTextureNode

Represents the depth of the current viewport as a texture. This module can be used in combination with viewport texture to achieve effects that require depth evaluation.

<a id="Constructor"></a>

## Constructor

### new ViewportDepthTextureNode( uvNode : Node, levelNode : Node, depthTexture : DepthTexture )

Constructs a new viewport depth texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

**depthTexture**

A depth texture. If not provided, uses a shared depth texture.

Default is `null`.

<a id="Source"></a>

## Source

[src/nodes/display/ViewportDepthTextureNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ViewportDepthTextureNode.js)
