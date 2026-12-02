> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ViewportTextureNode.html.md) · [API online](https://threejs.org/docs/pages/ViewportTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="ViewportTextureNode"></a>

# ViewportTextureNode

A special type of texture node which represents the data of the current viewport as a texture. The module extracts data from the current bound framebuffer with a copy operation so no extra render pass is required to produce the texture data (which is good for performance). `ViewportTextureNode` can be used as an input for a variety of effects like refractive or transmissive materials.

<a id="Constructor"></a>

## Constructor

### new ViewportTextureNode( uvNode : Node, levelNode : Node, framebufferTexture : Texture )

Constructs a new viewport texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

**framebufferTexture**

A framebuffer texture holding the viewport data. If not provided, a framebuffer texture is created automatically.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="defaultFramebuffer"></a>

### .defaultFramebuffer : FramebufferTexture

The reference framebuffer texture. This is used to store the framebuffer texture for the current render target. If the render target changes, a new framebuffer texture is created automatically.

Default is `null`.

<a id="generateMipmaps"></a>

### .generateMipmaps : boolean

Whether to generate mipmaps or not.

Default is `false`.

<a id="isOutputTextureNode"></a>

### .isOutputTextureNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.RENDER` since the node should extract the current contents of the bound framebuffer for each render call.

Default is `'render'`.

**Overrides:** [TextureNode#updateBeforeType](https://threejs.org/docs/pages/TextureNode.html#updateBeforeType)

<a id="Methods"></a>

## Methods

<a id="getTextureForReference"></a>

### .getTextureForReference( reference : RenderTarget | CanvasTarget ) : Texture

This methods returns a texture for the given render target or canvas target reference.

To avoid rendering errors, `ViewportTextureNode` must use unique framebuffer textures for different render contexts.

**reference**

The render target or canvas target reference.

Default is `null`.

**Returns:** The framebuffer texture.

<a id="Source"></a>

## Source

[src/nodes/display/ViewportTextureNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ViewportTextureNode.js)
