> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Texture3DNode.html.md) · [API online](https://threejs.org/docs/pages/Texture3DNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="Texture3DNode"></a>

# Texture3DNode

This type of uniform node represents a 3D texture.

<a id="Constructor"></a>

## Constructor

### new Texture3DNode( value : Data3DTexture, uvNode : Node.<(vec2|vec3)>, levelNode : Node.<int> )

Constructs a new 3D texture node.

**value**

The 3D texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isTexture3DNode"></a>

### .isTexture3DNode : boolean (readonly)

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

**Overrides:** [TextureNode#generateOffset](TextureNode.md#generateOffset)

**Returns:** The generated code snippet.

<a id="generateUV"></a>

### .generateUV( builder : NodeBuilder, uvNode : Node ) : string

Generates the uv code snippet.

**builder**

The current node builder.

**uvNode**

The uv node to generate code for.

**Overrides:** [TextureNode#generateUV](TextureNode.md#generateUV)

**Returns:** The generated code snippet.

<a id="getDefaultUV"></a>

### .getDefaultUV() : Node.<vec3>

Returns a default uv node which is in context of 3D textures a three-dimensional uv node.

**Overrides:** [TextureNode#getDefaultUV](TextureNode.md#getDefaultUV)

**Returns:** The default uv node.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return a fixed value `'texture3D'`.

**builder**

The current node builder.

**Overrides:** [TextureNode#getInputType](TextureNode.md#getInputType)

**Returns:** The input type.

<a id="normal"></a>

### .normal( uvNode : Node.<vec3> ) : Node.<vec3>

Computes the normal for the given uv. These texture coordiantes represent a position inside the 3D texture. Unlike geometric normals, this normal represents a slope or gradient of scalar data inside the 3D texture.

**uvNode**

The uv node that defines a position in the 3D texture.

**Returns:** The normal representing the slope/gradient in the data.

<a id="setUpdateMatrix"></a>

### .setUpdateMatrix( value : boolean )

Overwritten with an empty implementation since the `updateMatrix` flag is ignored for 3D textures. The uv transformation matrix is not applied to 3D textures.

**value**

The update toggle.

**Overrides:** [TextureNode#setUpdateMatrix](TextureNode.md#setUpdateMatrix)

<a id="Source"></a>

## Source

[src/nodes/accessors/Texture3DNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/Texture3DNode.js)
