> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TextureSizeNode.html.md) · [API online](https://threejs.org/docs/pages/TextureSizeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="TextureSizeNode"></a>

# TextureSizeNode

A node that represents the dimensions of a texture. The texture size is retrieved in the shader via built-in shader functions like `textureDimensions()` or `textureSize()`.

<a id="Constructor"></a>

## Constructor

### new TextureSizeNode( textureNode : TextureNode, levelNode : Node.<int> )

Constructs a new texture size node.

**textureNode**

A texture node which size should be retrieved.

**levelNode**

A level node which defines the requested mip.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isTextureSizeNode"></a>

### .isTextureSizeNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="levelNode"></a>

### .levelNode : Node.<int>

A level node which defines the requested mip.

Default is `null`.

<a id="textureNode"></a>

### .textureNode : TextureNode

A texture node which size should be retrieved.

<a id="Source"></a>

## Source

[src/nodes/accessors/TextureSizeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/TextureSizeNode.js)
