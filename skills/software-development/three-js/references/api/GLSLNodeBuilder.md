> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GLSLNodeBuilder.html.md) · [API online](https://threejs.org/docs/pages/GLSLNodeBuilder.html)

*Inheritance: NodeBuilder →*

<a id="GLSLNodeBuilder"></a>

# GLSLNodeBuilder

A node builder targeting GLSL.

This module generates GLSL shader code from node materials and also generates the respective bindings and vertex buffer definitions. These data are later used by the renderer to create render and compute pipelines for render objects.

<a id="Constructor"></a>

## Constructor

### new GLSLNodeBuilder( object : Object3D, renderer : Renderer )

Constructs a new GLSL node builder renderer.

**object**

The 3D object.

**renderer**

The renderer.

<a id="Properties"></a>

## Properties

<a id="builtins"></a>

### .builtins : Object.<string, Array.<string>>

A dictionary that holds for each shader stage an Array of used builtins.

<a id="extensions"></a>

### .extensions : Object.<string, Map.<string, Object>>

A dictionary that holds for each shader stage a Map of used extensions.

<a id="transforms"></a>

### .transforms : Array.<Object.<string, (AttributeNode|string)>>

An array that holds objects defining the varying and attribute data in context of Transform Feedback.

<a id="uniformGroups"></a>

### .uniformGroups : Object.<string, Object.<string, NodeUniformsGroup>>

A dictionary holds for each shader stage ('vertex', 'fragment', 'compute') another dictionary which manages UBOs per group ('render','frame','object').

<a id="Methods"></a>

## Methods

<a id="buildCode"></a>

### .buildCode()

Controls the code build of the shader stages.

**Overrides:** [NodeBuilder#buildCode](NodeBuilder.md#buildCode)

<a id="buildFunctionCode"></a>

### .buildFunctionCode( shaderNode : ShaderNodeInternal ) : string

Builds the given shader node.

**shaderNode**

The shader node.

**Overrides:** [NodeBuilder#buildFunctionCode](NodeBuilder.md#buildFunctionCode)

**Returns:** The GLSL function code.

<a id="enableDualSourceBlending"></a>

### .enableDualSourceBlending()

Enables dual source blending.

WebGL 2 can express this through the `WEBGL_blend_func_extended` extension, but WebGLBackend does not implement it.

**Overrides:** [NodeBuilder#enableDualSourceBlending](NodeBuilder.md#enableDualSourceBlending)

<a id="enableExtension"></a>

### .enableExtension( name : string, behavior : string, shaderStage : string )

Enables the given extension.

**name**

The extension name.

**behavior**

The extension behavior.

**shaderStage**

The shader stage.

Default is `this.shaderStage`.

<a id="enableHardwareClipping"></a>

### .enableHardwareClipping( planeCount : string )

Enables hardware clipping.

**planeCount**

The clipping plane count.

<a id="enableMultiview"></a>

### .enableMultiview()

Enables multiview.

<a id="enableShaderF16"></a>

### .enableShaderF16()

Enables 16 bit floats.

**Overrides:** [NodeBuilder#enableShaderF16](NodeBuilder.md#enableShaderF16)

<a id="enableSubGroups"></a>

### .enableSubGroups()

Enables subgroups.

**Overrides:** [NodeBuilder#enableSubGroups](NodeBuilder.md#enableSubGroups)

<a id="generateConstStatement"></a>

### .generateConstStatement( type : string, name : string, count : number ) : string

Returns a single const variable statement as a GLSL string for the given variable type and name.

**type**

The variable's type.

**name**

The variable's name.

**count**

The array length.

Default is `null`.

**Overrides:** [NodeBuilder#generateConstStatement](NodeBuilder.md#generateConstStatement)

**Returns:** The GLSL snippet that defines a const variable.

<a id="generatePBO"></a>

### .generatePBO( storageArrayElementNode : StorageArrayElementNode ) : string

Setups the Pixel Buffer Object (PBO) for the given storage buffer node.

**storageArrayElementNode**

The storage array element node.

**Returns:** The property name.

<a id="generateTexture"></a>

### .generateTexture( texture : Texture, textureProperty : string, uvSnippet : string, depthSnippet : string, offsetSnippet : string ) : string

Generates the GLSL snippet for sampling/loading the given texture.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**depthSnippet**

A GLSL snippet that represents the 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**Overrides:** [NodeBuilder#generateTexture](NodeBuilder.md#generateTexture)

**Returns:** The GLSL snippet.

<a id="generateTextureBias"></a>

### .generateTextureBias( texture : Texture, textureProperty : string, uvSnippet : string, biasSnippet : string, depthSnippet : string, offsetSnippet : string ) : string

Generates the GLSL snippet when sampling textures with a bias to the mip level.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**biasSnippet**

A GLSL snippet that represents the bias to apply to the mip level before sampling.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**Returns:** The GLSL snippet.

<a id="generateTextureCompare"></a>

### .generateTextureCompare( texture : Texture, textureProperty : string, uvSnippet : string, compareSnippet : string, depthSnippet : string, offsetSnippet : string, shaderStage : string ) : string

Generates the GLSL snippet for sampling a depth texture and comparing the sampled depth values against a reference value.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**compareSnippet**

A GLSL snippet that represents the reference value.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**shaderStage**

The shader stage this code snippet is generated for.

Default is `this.shaderStage`.

**Returns:** The GLSL snippet.

<a id="generateTextureGather"></a>

### .generateTextureGather( texture : Texture, textureProperty : string, uvSnippet : string, gatherSnippet : string, depthSnippet : string, offsetSnippet : string, flipYSnippet : string ) : string

Generates the GLSL snippet for gathering four texels from the given texture.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**gatherSnippet**

A GLSL snippet that represents the index of the channel to read.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**flipYSnippet**

A GLSL snippet that represents the y-flip. Only used for WebGL.

**Returns:** The GLSL snippet.

<a id="generateTextureGatherCompare"></a>

### .generateTextureGatherCompare( texture : Texture, textureProperty : string, uvSnippet : string, compareSnippet : string, depthSnippet : string, offsetSnippet : string, flipYSnippet : string ) : string

Generates the GLSL snippet for performing a depth comparison on four texels in the given depth texture.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**compareSnippet**

A GLSL snippet that represents the reference value.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**flipYSnippet**

A GLSL snippet that represents the y-flip. Only used for WebGL.

**Returns:** The GLSL snippet.

<a id="generateTextureGrad"></a>

### .generateTextureGrad( texture : Texture, textureProperty : string, uvSnippet : string, gradSnippet : Array.<string>, depthSnippet : string, offsetSnippet : string ) : string

Generates the GLSL snippet for sampling/loading the given texture using explicit gradients.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**gradSnippet**

An array holding both gradient GLSL snippets.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**Returns:** The GLSL snippet.

<a id="generateTextureLevel"></a>

### .generateTextureLevel( texture : Texture, textureProperty : string, uvSnippet : string, levelSnippet : string, depthSnippet : string, offsetSnippet : string ) : string

Generates the GLSL snippet when sampling textures with explicit mip level.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**levelSnippet**

A GLSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

**depthSnippet**

A GLSL snippet that represents 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**Returns:** The GLSL snippet.

<a id="generateTextureLoad"></a>

### .generateTextureLoad( texture : Texture, textureProperty : string, uvIndexSnippet : string, levelSnippet : string, depthSnippet : string, offsetSnippet : string ) : string

Generates the GLSL snippet that reads a single texel from a texture without sampling or filtering.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**uvIndexSnippet**

A GLSL snippet that represents texture coordinates used for sampling.

**levelSnippet**

A GLSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

**depthSnippet**

A GLSL snippet that represents the 0-based texture array index to sample.

**offsetSnippet**

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

**Returns:** The GLSL snippet.

<a id="generateTextureSize"></a>

### .generateTextureSize( texture : Texture, textureProperty : string, levelSnippet : string ) : string

Generates the GLSL snippet that resolves the dimensions of the given texture.

**texture**

The texture.

**textureProperty**

The name of the texture uniform in the shader.

**levelSnippet**

A GLSL snippet that represents the mip level.

**Overrides:** [NodeBuilder#generateTextureSize](NodeBuilder.md#generateTextureSize)

**Returns:** The GLSL snippet.

<a id="generateVarStatement"></a>

### .generateVarStatement( type : string, name : string, count : number ) : string

Returns a single variable statement as a GLSL string for the given variable type and name.

**type**

The variable's type.

**name**

The variable's name.

**count**

The array length.

Default is `null`.

**Overrides:** [NodeBuilder#generateVarStatement](NodeBuilder.md#generateVarStatement)

**Returns:** The GLSL snippet that defines a variable.

<a id="getAttributes"></a>

### .getAttributes( shaderStage : string ) : string

Returns the shader attributes of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Overrides:** [NodeBuilder#getAttributes](NodeBuilder.md#getAttributes)

**Returns:** The GLSL snippet that defines the shader attributes.

<a id="getBitcastMethod"></a>

### .getBitcastMethod( type : string, inputType : string ) : string

Returns the bitcast method name for a given input and outputType.

**type**

The output type to bitcast to.

**inputType**

The input type of the.

**Returns:** The resolved GLSL bitcast invocation.

<a id="getClipDistance"></a>

### .getClipDistance() : string

Returns the clip distances builtin.

**Returns:** The clip distances builtin.

<a id="getDrawIndex"></a>

### .getDrawIndex() : string

Returns the draw index builtin.

**Overrides:** [NodeBuilder#getDrawIndex](NodeBuilder.md#getDrawIndex)

**Returns:** The drawIndex shader string. Returns `null` if `WEBGL_multi_draw` isn't supported by the device.

<a id="getExtensions"></a>

### .getExtensions( shaderStage : string ) : string

Returns the enabled extensions of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Returns:** The GLSL snippet that defines the enabled extensions.

<a id="getFloatPackingMethod"></a>

### .getFloatPackingMethod( encoding : string, layout : string ) : string

Returns the float packing method name for a given numeric encoding.

**encoding**

The numeric encoding that describes how the float values are mapped to the integer range.

**layout**

The component layout of the packed integer.

Default is `'2x16'`.

**Returns:** The resolved GLSL float packing method name.

<a id="getFloatUnpackingMethod"></a>

### .getFloatUnpackingMethod( encoding : string, layout : string ) : string

Returns the float unpacking method name for a given numeric encoding.

**encoding**

The numeric encoding that describes how the integer values are mapped to the float range.

**layout**

The component layout of the packed integer.

Default is `'2x16'`.

**Returns:** The resolved GLSL float unpacking method name.

<a id="getFragCoord"></a>

### .getFragCoord() : string

Returns the frag coord builtin.

**Overrides:** [NodeBuilder#getFragCoord](NodeBuilder.md#getFragCoord)

**Returns:** The frag coord builtin.

<a id="getFragDepth"></a>

### .getFragDepth() : string

Returns the frag depth builtin.

**Returns:** The frag depth builtin.

<a id="getFrontFacing"></a>

### .getFrontFacing() : string

Returns the front facing builtin.

**Overrides:** [NodeBuilder#getFrontFacing](NodeBuilder.md#getFrontFacing)

**Returns:** The front facing builtin.

<a id="getInstanceIndex"></a>

### .getInstanceIndex() : string

Contextually returns either the vertex stage instance index builtin or the linearized index of an compute invocation within a grid of workgroups.

**Overrides:** [NodeBuilder#getInstanceIndex](NodeBuilder.md#getInstanceIndex)

**Returns:** The instance index.

<a id="getInvocationLocalIndex"></a>

### .getInvocationLocalIndex() : string

Returns a builtin representing the index of an invocation within its workgroup.

**Returns:** The invocation local index.

<a id="getInvocationSubgroupIndex"></a>

### .getInvocationSubgroupIndex()

Returns a builtin representing the index of an invocation within its subgroup.

**Overrides:** [NodeBuilder#getInvocationSubgroupIndex](NodeBuilder.md#getInvocationSubgroupIndex)

<a id="getMethod"></a>

### .getMethod( method : string ) : string

Returns the native shader method name for a given generic name.

**method**

The method name to resolve.

**Overrides:** [NodeBuilder#getMethod](NodeBuilder.md#getMethod)

**Returns:** The resolved GLSL method name.

<a id="getOutputStructName"></a>

### .getOutputStructName() : string

Returns the output struct name. Not relevant for GLSL.

**Overrides:** [NodeBuilder#getOutputStructName](NodeBuilder.md#getOutputStructName)

<a id="getPropertyName"></a>

### .getPropertyName( node : Node, shaderStage : string ) : string

Returns a GLSL snippet that represents the property name of the given node.

**node**

The node.

**shaderStage**

The shader stage this code snippet is generated for.

Default is `this.shaderStage`.

**Overrides:** [NodeBuilder#getPropertyName](NodeBuilder.md#getPropertyName)

**Returns:** The property name.

<a id="getStructMembers"></a>

### .getStructMembers( struct : StructTypeNode ) : string

Returns the members of the given struct type node as a GLSL string.

**struct**

The struct type node.

**Returns:** The GLSL snippet that defines the struct members.

<a id="getStructs"></a>

### .getStructs( shaderStage : string ) : string

Returns the structs of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Returns:** The GLSL snippet that defines the structs.

<a id="getSubgroupIndex"></a>

### .getSubgroupIndex()

Returns a builtin representing the index of the current invocation's subgroup within its workgroup.

**Overrides:** [NodeBuilder#getSubgroupIndex](NodeBuilder.md#getSubgroupIndex)

<a id="getSubgroupSize"></a>

### .getSubgroupSize()

Returns a builtin representing the size of a subgroup within the current shader.

**Overrides:** [NodeBuilder#getSubgroupSize](NodeBuilder.md#getSubgroupSize)

<a id="getTernary"></a>

### .getTernary( condSnippet : string, ifSnippet : string, elseSnippet : string ) : string

Returns the native snippet for a ternary operation.

**condSnippet**

The condition determining which expression gets resolved.

**ifSnippet**

The expression to resolve to if the condition is true.

**elseSnippet**

The expression to resolve to if the condition is false.

**Overrides:** [NodeBuilder#getTernary](NodeBuilder.md#getTernary)

**Returns:** The resolved method name.

<a id="getTransforms"></a>

### .getTransforms( shaderStage : string ) : string

Returns the transforms of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Returns:** The GLSL snippet that defines the transforms.

<a id="getTypeFromAttribute"></a>

### .getTypeFromAttribute( attribute : BufferAttribute ) : string

Returns the type for a given buffer attribute.

**attribute**

The buffer attribute.

**Overrides:** [NodeBuilder#getTypeFromAttribute](NodeBuilder.md#getTypeFromAttribute)

**Returns:** The type.

<a id="getUniformBufferName"></a>

### .getUniformBufferName( uniform : NodeUniform, shaderStage : string ) : string

Returns the uniform block name of the given buffer uniform.

**uniform**

The buffer uniform.

**shaderStage**

The shader stage.

**Returns:** The uniform block name.

<a id="getUniformFromNode"></a>

### .getUniformFromNode( node : UniformNode, type : string, shaderStage : string, name : string ) : NodeUniform

This method is one of the more important ones since it's responsible for generating a matching binding instance for the given uniform node.

These bindings are later used in the renderer to create bind groups and layouts.

**node**

The uniform node.

**type**

The node data type.

**shaderStage**

The shader stage.

**name**

An optional uniform name.

Default is `null`.

**Overrides:** [NodeBuilder#getUniformFromNode](NodeBuilder.md#getUniformFromNode)

**Returns:** The node uniform object.

<a id="getUniforms"></a>

### .getUniforms( shaderStage : string ) : string

Returns the uniforms of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Overrides:** [NodeBuilder#getUniforms](NodeBuilder.md#getUniforms)

**Returns:** The GLSL snippet that defines the uniforms.

<a id="getVaryings"></a>

### .getVaryings( shaderStage : string ) : string

Returns the varyings of the given shader stage as a GLSL string.

**shaderStage**

The shader stage.

**Overrides:** [NodeBuilder#getVaryings](NodeBuilder.md#getVaryings)

**Returns:** The GLSL snippet that defines the varyings.

<a id="getVectorSelect"></a>

### .getVectorSelect( condSnippet : string, ifSnippet : string, elseSnippet : string, type : string ) : string

Returns the native snippet for a genuinely per-component vector select. GLSL has no vector ternary, so `float` types use `mix()`'s `bvecN`\-selector overload; `int`/`uint`/`bool` types use an arithmetic select instead, since that overload doesn't exist for them.

**condSnippet**

The per-component boolean (`bvecN`) condition.

**ifSnippet**

The vector expression selected where `condSnippet` is `true`.

**elseSnippet**

The vector expression selected where `condSnippet` is `false`.

**type**

The (vector) type of `ifSnippet`/`elseSnippet`.

**Overrides:** [NodeBuilder#getVectorSelect](NodeBuilder.md#getVectorSelect)

**Returns:** The resolved method name.

<a id="getVertexIndex"></a>

### .getVertexIndex() : string

Returns the vertex index builtin.

**Overrides:** [NodeBuilder#getVertexIndex](NodeBuilder.md#getVertexIndex)

**Returns:** The vertex index.

<a id="isAvailable"></a>

### .isAvailable( name : string ) : boolean

Whether the requested feature is available or not.

**name**

The requested feature.

**Overrides:** [NodeBuilder#isAvailable](NodeBuilder.md#isAvailable)

**Returns:** Whether the requested feature is supported or not.

<a id="isFlipY"></a>

### .isFlipY() : boolean

Whether to flip texture data along its vertical axis or not.

**Overrides:** [NodeBuilder#isFlipY](NodeBuilder.md#isFlipY)

**Returns:** Returns always `true` in context of GLSL.

<a id="isReservedKeyword"></a>

### .isReservedKeyword( name : string ) : boolean

Returns whether the given name is a reserved keyword of GLSL.

**name**

The name to test.

**Overrides:** [NodeBuilder#isReservedKeyword](NodeBuilder.md#isReservedKeyword)

**Returns:** Whether the name is a reserved keyword or not.

<a id="needsToWorkingColorSpace"></a>

### .needsToWorkingColorSpace( texture : Texture ) : boolean

Checks if the given texture requires a manual conversion to the working color space.

**texture**

The texture to check.

**Overrides:** [NodeBuilder#needsToWorkingColorSpace](NodeBuilder.md#needsToWorkingColorSpace)

**Returns:** Whether the given texture requires a conversion to working color space or not.

<a id="registerTransform"></a>

### .registerTransform( varyingName : string, attributeNode : AttributeNode )

Registers a transform in context of Transform Feedback.

**varyingName**

The varying name.

**attributeNode**

The attribute node.

<a id="setupPBO"></a>

### .setupPBO( storageBufferNode : StorageBufferNode )

Setups the Pixel Buffer Object (PBO) for the given storage buffer node.

**storageBufferNode**

The storage buffer node.

<a id="Source"></a>

## Source

[src/renderers/webgl-fallback/nodes/GLSLNodeBuilder.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/webgl-fallback/nodes/GLSLNodeBuilder.js)
