> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PassTextureNode.html.md) · [API online](https://threejs.org/docs/pages/PassTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="PassTextureNode"></a>

# PassTextureNode

Represents the texture of a pass node.

<a id="Constructor"></a>

## Constructor

### new PassTextureNode( passNode : PassNode, texture : Texture )

Constructs a new pass texture node.

**passNode**

The pass node.

**texture**

The output texture.

<a id="Properties"></a>

## Properties

<a id="isPassTextureNode"></a>

### .isPassTextureNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="passNode"></a>

### .passNode : PassNode

A reference to the pass node.

<a id="Source"></a>

## Source

[src/nodes/display/PassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/PassNode.js)
