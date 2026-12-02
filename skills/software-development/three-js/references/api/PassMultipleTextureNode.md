> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PassMultipleTextureNode.html.md) · [API online](https://threejs.org/docs/pages/PassMultipleTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode → PassTextureNode →*

<a id="PassMultipleTextureNode"></a>

# PassMultipleTextureNode

An extension of `PassTextureNode` which allows to manage more than one internal texture. Relevant for the `getPreviousTexture()` related API.

<a id="Constructor"></a>

## Constructor

### new PassMultipleTextureNode( passNode : PassNode, textureName : string, previousTexture : boolean )

Constructs a new pass texture node.

**passNode**

The pass node.

**textureName**

The output texture name.

**previousTexture**

Whether previous frame data should be used or not.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="isPassMultipleTextureNode"></a>

### .isPassMultipleTextureNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="previousTexture"></a>

### .previousTexture : boolean

Whether previous frame data should be used or not.

<a id="textureName"></a>

### .textureName : string

The output texture name.

<a id="Methods"></a>

## Methods

<a id="updateTexture"></a>

### .updateTexture()

Updates the texture reference of this node.

<a id="Source"></a>

## Source

[src/nodes/display/PassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/PassNode.js)
