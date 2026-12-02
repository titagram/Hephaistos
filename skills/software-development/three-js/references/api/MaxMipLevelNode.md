> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaxMipLevelNode.html.md) · [API online](https://threejs.org/docs/pages/MaxMipLevelNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode →*

<a id="MaxMipLevelNode"></a>

# MaxMipLevelNode

A special type of uniform node that computes the maximum mipmap level for a given texture node.

## Code Example

```js
const level = maxMipLevel( textureNode );
```

<a id="Constructor"></a>

## Constructor

### new MaxMipLevelNode( textureNode : TextureNode )

Constructs a new max mip level node.

**textureNode**

The texture node to compute the max mip level for.

<a id="Properties"></a>

## Properties

<a id="texture"></a>

### .texture : Texture (readonly)

The texture.

<a id="textureNode"></a>

### .textureNode : TextureNode (readonly)

The texture node to compute the max mip level for.

<a id="updateType"></a>

### .updateType : string

The `updateType` is set to `NodeUpdateType.FRAME` since the node updates the texture once per frame in its [MaxMipLevelNode#update](https://threejs.org/docs/pages/MaxMipLevelNode.html#update) method.

Default is `'frame'`.

**Overrides:** [UniformNode#updateType](https://threejs.org/docs/pages/UniformNode.html#updateType)

<a id="Source"></a>

## Source

[src/nodes/utils/MaxMipLevelNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/MaxMipLevelNode.js)
