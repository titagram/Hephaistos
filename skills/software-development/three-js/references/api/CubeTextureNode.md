> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeTextureNode.html.md) · [API online](https://threejs.org/docs/pages/CubeTextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="CubeTextureNode"></a>

# CubeTextureNode

This type of uniform node represents a cube texture.

<a id="Constructor"></a>

## Constructor

### new CubeTextureNode( value : CubeTexture, uvNode : Node.<vec3>, levelNode : Node.<int>, biasNode : Node.<float> )

Constructs a new cube texture node.

**value**

The cube texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isCubeTextureNode"></a>

### .isCubeTextureNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="generateUV"></a>

### .generateUV( builder : NodeBuilder, cubeUV : Node ) : string

Generates the uv code snippet.

**builder**

The current node builder.

**cubeUV**

The uv node to generate code for.

**Overrides:** [TextureNode#generateUV](TextureNode.md#generateUV)

**Returns:** The generated code snippet.

<a id="getDefaultUV"></a>

### .getDefaultUV() : Node.<vec3>

Returns a default uvs based on the mapping type of the cube texture.

**Overrides:** [TextureNode#getDefaultUV](TextureNode.md#getDefaultUV)

**Returns:** The default uv attribute.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return the appropriate cube texture type.

**builder**

The current node builder.

**Overrides:** [TextureNode#getInputType](TextureNode.md#getInputType)

**Returns:** The input type.

<a id="setUpdateMatrix"></a>

### .setUpdateMatrix( value : boolean )

Overwritten with an empty implementation since the `updateMatrix` flag is ignored for cube textures. The uv transformation matrix is not applied to cube textures.

**value**

The update toggle.

**Overrides:** [TextureNode#setUpdateMatrix](TextureNode.md#setUpdateMatrix)

<a id="setupUV"></a>

### .setupUV( builder : NodeBuilder, uvNode : Node ) : Node

Setups the uv node. Depending on the backend as well as the texture type, it might be necessary to modify the uv node for correct sampling.

**builder**

The current node builder.

**uvNode**

The uv node to setup.

**Overrides:** [TextureNode#setupUV](TextureNode.md#setupUV)

**Returns:** The updated uv node.

<a id="Source"></a>

## Source

[src/nodes/accessors/CubeTextureNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/CubeTextureNode.js)
