> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StorageTexture3DNode.html.md) · [API online](https://threejs.org/docs/pages/StorageTexture3DNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode → StorageTextureNode →*

<a id="StorageTexture3DNode"></a>

# StorageTexture3DNode

This special version of a texture node can be used to write data into a 3D storage texture with a compute shader.

<a id="Constructor"></a>

## Constructor

### new StorageTexture3DNode( value : Storage3DTexture, uvNode : Node.<vec3>, storeNode : Node )

Constructs a new 3D storage texture node.

**value**

The 3D storage texture.

**uvNode**

The uv node.

**storeNode**

The value node that should be stored in the texture.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isStorageTexture3DNode"></a>

### .isStorageTexture3DNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="generateOffset"></a>

### .generateOffset( builder : NodeBuilder, offsetNode : Node ) : string

Generates the offset code snippet.

**builder**

The current node builder.

**offsetNode**

The offset node to generate code for.

**Overrides:** [StorageTextureNode#generateOffset](https://threejs.org/docs/pages/StorageTextureNode.html#generateOffset)

**Returns:** The generated code snippet.

<a id="generateUV"></a>

### .generateUV( builder : NodeBuilder, uvNode : Node ) : string

Generates the uv code snippet.

**builder**

The current node builder.

**uvNode**

The uv node to generate code for.

**Overrides:** [StorageTextureNode#generateUV](https://threejs.org/docs/pages/StorageTextureNode.html#generateUV)

**Returns:** The generated code snippet.

<a id="getDefaultUV"></a>

### .getDefaultUV() : Node.<vec3>

Returns a default uv node which is in context of 3D textures a three-dimensional uv node.

**Overrides:** [StorageTextureNode#getDefaultUV](https://threejs.org/docs/pages/StorageTextureNode.html#getDefaultUV)

**Returns:** The default uv node.

<a id="setUpdateMatrix"></a>

### .setUpdateMatrix( value : boolean )

Overwritten with an empty implementation since the `updateMatrix` flag is ignored for 3D textures. The uv transformation matrix is not applied to 3D textures.

**value**

The update toggle.

**Overrides:** [StorageTextureNode#setUpdateMatrix](https://threejs.org/docs/pages/StorageTextureNode.html#setUpdateMatrix)

<a id="Source"></a>

## Source

[src/nodes/accessors/StorageTexture3DNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/StorageTexture3DNode.js)
