> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TextureNode.html.md) · [API online](https://threejs.org/docs/pages/TextureNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode →*

<a id="TextureNode"></a>

# TextureNode

This type of uniform node represents a 2D texture.

<a id="Constructor"></a>

## Constructor

### new TextureNode( value : Texture, uvNode : Node.<(vec2|vec3)>, levelNode : Node.<int>, biasNode : Node.<float> )

Constructs a new texture node.

**value**

The texture.

Default is `EmptyTexture`.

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

<a id="biasNode"></a>

### .biasNode : Node.<float>

Represents the bias to be applied during level-of-detail computation.

Default is `null`.

<a id="compareNode"></a>

### .compareNode : Node.<float>

Represents a reference value a texture sample is compared to.

Default is `null`.

<a id="depthNode"></a>

### .depthNode : Node.<int>

When using texture arrays, the depth node defines the layer to select.

Default is `null`.

<a id="gatherNode"></a>

### .gatherNode : Node.<int>

Represents the optional index constant of the channel to gather. This must be in range \[0, 3\] and a compile-time constant.

Default is `null`.

<a id="gradNode"></a>

### .gradNode : Array.<Node.<vec2>>

When defined, a texture is sampled using explicit gradients.

Default is `null`.

<a id="isTextureNode"></a>

### .isTextureNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="levelNode"></a>

### .levelNode : Node.<int>

Represents the mip level that should be selected.

Default is `null`.

<a id="mergeable"></a>

### .mergeable : boolean

Whether the uniform may be merged with other uniforms at compile-time.

Default is `true`.

<a id="offsetNode"></a>

### .offsetNode : Node.<(ivec2|ivec3)>

Represents the optional texel offset applied to the unnormalized texture coordinate before sampling the texture.

Default is `null`.

<a id="referenceNode"></a>

### .referenceNode : Node

The reference node.

Default is `null`.

<a id="sampler"></a>

### .sampler : boolean

Whether texture values should be sampled or fetched.

Default is `true`.

<a id="updateMatrix"></a>

### .updateMatrix : boolean

Whether the uv transformation matrix should be automatically updated or not. Use `setUpdateMatrix()` if you want to change the value of the property.

Default is `false`.

<a id="uvNode"></a>

### .uvNode : Node.<(vec2|vec3)>

Represents the texture coordinates.

Default is `null`.

<a id="value"></a>

### .value : Texture

The texture value.

**Overrides:** [UniformNode#value](https://threejs.org/docs/pages/UniformNode.html#value)

<a id="Methods"></a>

## Methods

<a id="bias"></a>

### .bias( biasNode : Node.<float> ) : TextureNode

Samples the texture with the given bias.

**biasNode**

The bias node.

**Returns:** A texture node representing the texture sample.

<a id="blur"></a>

### .blur( amountNode : Node.<float> ) : TextureNode

Samples a blurred version of the texture by defining an internal bias.

**amountNode**

How blurred the texture should be.

**Returns:** A texture node representing the texture sample.

<a id="clone"></a>

### .clone() : TextureNode

Clones the texture node.

**Returns:** The cloned texture node.

<a id="compare"></a>

### .compare( compareNode : Node.<float> ) : TextureNode

Samples the texture by executing a compare operation.

**compareNode**

The node that defines the compare value.

**Returns:** A texture node representing the texture sample.

<a id="customCacheKey"></a>

### .customCacheKey() : number

Overwritten since the texture's type and filters influence the generated shader code.

**Overrides:** [UniformNode#customCacheKey](https://threejs.org/docs/pages/UniformNode.html#customCacheKey)

**Returns:** The custom cache key.

<a id="depth"></a>

### .depth( depthNode : Node.<int> ) : TextureNode

Samples the texture by defining a depth node.

**depthNode**

The depth node.

**Returns:** A texture node representing the texture sample.

<a id="gather"></a>

### .gather( gatherNode : Node.<int> ) : TextureNode

Gathers four texels from the texture.

**gatherNode**

The index of the channel to read. This must be in range \[0, 3\] and a compile-time constant.

Default is `0`.

**Returns:** A texture node representing the texture sample.

<a id="generate"></a>

### .generate( builder : NodeBuilder, output : string ) : string

Generates the code snippet of the texture node.

**builder**

The current node builder.

**output**

The current output.

**Overrides:** [UniformNode#generate](https://threejs.org/docs/pages/UniformNode.html#generate)

**Returns:** The generated code snippet.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Overwritten since the node type is inferred from the texture type.

**builder**

The current node builder.

**Overrides:** [UniformNode#generateNodeType](https://threejs.org/docs/pages/UniformNode.html#generateNodeType)

**Returns:** The node type.

<a id="generateOffset"></a>

### .generateOffset( builder : NodeBuilder, offsetNode : Node ) : string

Generates the offset code snippet.

**builder**

The current node builder.

**offsetNode**

The offset node to generate code for.

**Returns:** The generated code snippet.

<a id="generateSnippet"></a>

### .generateSnippet( builder : NodeBuilder, textureProperty : string, uvSnippet : string, levelSnippet : string, biasSnippet : string, depthSnippet : string, compareSnippet : string, gradSnippet : Array.<string>, gatherSnippet : string, offsetSnippet : string, flipYSnippet : string ) : string

Generates the snippet for the texture sampling.

**builder**

The current node builder.

**textureProperty**

The texture property.

**uvSnippet**

The uv snippet.

**levelSnippet**

The level snippet.

**biasSnippet**

The bias snippet.

**depthSnippet**

The depth snippet.

**compareSnippet**

The compare snippet.

**gradSnippet**

The grad snippet.

**gatherSnippet**

The gather snippet.

**offsetSnippet**

The offset snippet.

**flipYSnippet**

The y-flip snippet. Only used for WebGL.

**Returns:** The generated code snippet.

<a id="generateUV"></a>

### .generateUV( builder : NodeBuilder, uvNode : Node ) : string

Generates the uv code snippet.

**builder**

The current node builder.

**uvNode**

The uv node to generate code for.

**Returns:** The generated code snippet.

<a id="getBase"></a>

### .getBase() : TextureNode

Returns the base texture of this node.

**Returns:** The base texture node.

<a id="getDefaultUV"></a>

### .getDefaultUV() : AttributeNode.<vec2>

Returns a default uvs based on the current texture's channel.

**Returns:** The default uvs.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return a fixed value `'texture'`.

**builder**

The current node builder.

**Overrides:** [UniformNode#getInputType](https://threejs.org/docs/pages/UniformNode.html#getInputType)

**Returns:** The input type.

<a id="getSampler"></a>

### .getSampler() : boolean

Returns the sampler value.

**Returns:** The sampler value.

<a id="getTransformedUV"></a>

### .getTransformedUV( uvNode : Node ) : Node

Transforms the given uv node with the texture transformation matrix.

**uvNode**

The uv node to transform.

**Returns:** The transformed uv node.

<a id="getUniformHash"></a>

### .getUniformHash( builder : NodeBuilder ) : string

Overwritten since the uniform hash is defined by the texture's UUID - if mergeable - and the hash of its reference node otherwise.

**builder**

The current node builder.

**Overrides:** [UniformNode#getUniformHash](UniformNode.md#getUniformHash)

**Returns:** The uniform hash.

<a id="grad"></a>

### .grad( gradNodeX : Node.<vec2>, gradNodeY : Node.<vec2> ) : TextureNode

Samples the texture using an explicit gradient.

**gradNodeX**

The gradX node.

**gradNodeY**

The gradY node.

**Returns:** A texture node representing the texture sample.

<a id="isSampleCompare"></a>

### .isSampleCompare() : boolean

Returns `true` if the texture is sampled with a depth comparison, meaning the node must be bound with a comparison sampler.

**Returns:** Whether comparison sampling is used or not.

<a id="level"></a>

### .level( levelNode : Node.<int> ) : TextureNode

Samples a specific mip of the texture.

**levelNode**

The mip level to sample.

**Returns:** A texture node representing the texture sample.

<a id="load"></a>

### .load( uvNode : Node.<uvec2> ) : TextureNode

TSL function for creating a texture node that fetches/loads texels without interpolation.

**uvNode**

The uv node.

**Returns:** A texture node representing the texture load.

<a id="offset"></a>

### .offset( offsetNode : Node.<ivec2> ) : TextureNode

Samples the texture by defining an offset node.

**offsetNode**

The offset node.

**Returns:** A texture node representing the texture sample.

<a id="sample"></a>

### .sample( uvNode : Node ) : TextureNode

Samples the texture with the given uv node.

**uvNode**

The uv node.

**Returns:** A texture node representing the texture sample.

<a id="setSampler"></a>

### .setSampler( value : boolean ) : TextureNode

Sets the sampler value.

**value**

The sampler value to set.

**Returns:** A reference to this texture node.

<a id="setUpdateMatrix"></a>

### .setUpdateMatrix( value : boolean ) : TextureNode

Defines whether the uv transformation matrix should automatically be updated or not.

**value**

The update toggle.

**Returns:** A reference to this node.

<a id="setup"></a>

### .setup( builder : NodeBuilder )

Setups texture node by preparing the internal nodes for code generation.

**builder**

The current node builder.

**Overrides:** [UniformNode#setup](https://threejs.org/docs/pages/UniformNode.html#setup)

<a id="setupUV"></a>

### .setupUV( builder : NodeBuilder, uvNode : Node ) : Node

Setups the uv node. Depending on the backend as well as texture's image and type, it might be necessary to modify the uv node for correct sampling.

**builder**

The current node builder.

**uvNode**

The uv node to setup.

**Returns:** The updated uv node.

<a id="size"></a>

### .size( levelNode : Node.<int> ) : TextureSizeNode

Returns the texture size of the requested level.

**levelNode**

The level to compute the size for.

**Returns:** The texture size.

<a id="updateReference"></a>

### .updateReference( state : any ) : Texture

Overwritten to always return the texture reference of the node.

**state**

This method can be invocated in different contexts so `state` can refer to any object type.

**Overrides:** [UniformNode#updateReference](https://threejs.org/docs/pages/UniformNode.html#updateReference)

**Returns:** The texture reference.

<a id="Source"></a>

## Source

[src/nodes/accessors/TextureNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/TextureNode.js)
