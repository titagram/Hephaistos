> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RenderTarget.html.md) · [API online](https://threejs.org/docs/pages/RenderTarget.html)

*Inheritance: EventDispatcher →*

<a id="RenderTarget"></a>

# RenderTarget

A render target is a buffer where the video card draws pixels for a scene that is being rendered in the background. It is used in different effects, such as applying postprocessing to a rendered image before displaying it on the screen.

<a id="Constructor"></a>

## Constructor

### new RenderTarget( width : number, height : number, options : RenderTarget~Options )

Constructs a new render target.

**width**

The width of the render target.

Default is `1`.

**height**

The height of the render target.

Default is `1`.

**options**

The configuration object.

<a id="Properties"></a>

## Properties

<a id="depth"></a>

### .depth : number

The depth of the render target.

Default is `1`.

<a id="depthBuffer"></a>

### .depthBuffer : boolean

Whether to allocate a depth buffer or not.

Default is `true`.

<a id="depthTexture"></a>

### .depthTexture : DepthTexture

Instead of saving the depth in a renderbuffer, a texture can be used instead which is useful for further processing e.g. in context of post-processing.

Default is `null`.

<a id="height"></a>

### .height : number

The height of the render target.

Default is `1`.

<a id="isRenderTarget"></a>

### .isRenderTarget : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="multiview"></a>

### .multiview : boolean

Whether to this target is used in multiview rendering.

Default is `false`.

<a id="resolveColorBuffer"></a>

### .resolveColorBuffer : boolean

Whether to resolve the color buffer or not. When set to `false`, the color attachments do not receive the resolved (single-sampled) output of a render pass and the render target's textures are left untouched. The rendered content is then only accessible within the render pass itself.

Only relevant for multisampled render targets.

Default is `true`.

<a id="resolveDepthBuffer"></a>

### .resolveDepthBuffer : boolean

Whether to resolve the depth buffer or not. When set to `false`, the depth texture does not receive the resolved depth output of a render pass which saves memory bandwidth. Use this setting when the depth data of a render pass are not required afterwards.

Only relevant for multisampled render targets in WebGL. WebGPU does not support depth resolves; sampling the depth texture of a multisampled render target accesses the multisampled data directly, see [RenderTarget#storeMultisampledDepthBuffer](#storeMultisampledDepthBuffer).

Default is `true`.

<a id="resolveStencilBuffer"></a>

### .resolveStencilBuffer : boolean

Whether to resolve the stencil buffer or not. Analogous to [RenderTarget#resolveDepthBuffer](#resolveDepthBuffer) but for the stencil aspect.

Default is `true`.

<a id="samples"></a>

### .samples : number

The number of MSAA samples.

A value of `0` disables MSAA.

Default is `0`.

<a id="scissor"></a>

### .scissor : Vector4

A rectangular area inside the render target's viewport. Fragments that are outside the area will be discarded.

Default is `(0,0,width,height)`.

<a id="scissorTest"></a>

### .scissorTest : boolean

Indicates whether the scissor test should be enabled when rendering into this render target or not.

Default is `false`.

<a id="stencilBuffer"></a>

### .stencilBuffer : boolean

Whether to allocate a stencil buffer or not.

Default is `false`.

<a id="storeMultisampledColorBuffer"></a>

### .storeMultisampledColorBuffer : boolean

Whether to store the multisampled color buffer or not. When set to `false`, the multisampled data are discarded at the end of a render pass, right after they have been resolved. This saves memory bandwidth, especially on tile-based GPUs, and is the recommended setting for render targets that are fully redrawn each frame and whose output is only accessed via the resolved textures (e.g. scene passes in post-processing chains).

Must be kept `true` when the multisampled data are needed after the render pass ends, e.g. when rendering into the target without clearing or when the scene contains transmissive objects which require a mid-pass framebuffer copy.

Default is `true`.

<a id="storeMultisampledDepthBuffer"></a>

### .storeMultisampledDepthBuffer : boolean

Whether to store the multisampled depth buffer or not. When set to `false`, the multisampled depth data are discarded at the end of a render pass which saves memory bandwidth.

Must be kept `true` in WebGPU when the depth texture of a multisampled render target is sampled (e.g. by depth-based post-processing effects) since depth is read directly from the multisampled data.

Default is `true`.

<a id="storeMultisampledStencilBuffer"></a>

### .storeMultisampledStencilBuffer : boolean

Whether to store the multisampled stencil buffer or not. Analogous to [RenderTarget#storeMultisampledDepthBuffer](#storeMultisampledDepthBuffer) but for the stencil aspect.

Default is `true`.

<a id="texture"></a>

### .texture : Texture

The texture representing the default color attachment.

<a id="textures"></a>

### .textures : Array.<Texture>

An array of textures. Each color attachment is represented as a separate texture. Has at least a single entry for the default color attachment.

<a id="useArrayDepthTexture"></a>

### .useArrayDepthTexture : boolean

Whether to create the depth texture as an array texture for per-layer depth testing. This is separate from multiview so layered render targets can use array depth without the multiview extension.

Default is `false`.

<a id="viewport"></a>

### .viewport : Vector4

A rectangular area representing the render target's viewport.

Default is `(0,0,width,height)`.

<a id="width"></a>

### .width : number

The width of the render target.

Default is `1`.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : RenderTarget

Returns a new render target with copied values from this instance.

**Returns:** A clone of this instance.

<a id="copy"></a>

### .copy( source : RenderTarget ) : RenderTarget

Copies the settings of the given render target. This is a structural copy so no resources are shared between render targets after the copy. That includes all MRT textures and the depth texture.

**source**

The render target to copy.

**Returns:** A reference to this instance.

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

This also frees the resources of the render target's textures. There is no need to dispose them separately.

<a id="Fires"></a>

##### Fires:

*   RenderTarget#event:dispose

<a id="setSize"></a>

### .setSize( width : number, height : number, depth : number )

Sets the size of this render target.

**width**

The width.

**height**

The height.

**depth**

The depth.

Default is `1`.

## Type Definitions

<a id="Options"></a>

### .Options

Render target options.

**generateMipmaps**  
boolean

Whether to generate mipmaps or not.

Default is `false`.

**mipmapsAutoUpdate**  
boolean

Whether to regenerate mipmaps automatically after rendering or not.

Default is `true`.

**magFilter**  
number

The mag filter.

Default is `LinearFilter`.

**minFilter**  
number

The min filter.

Default is `LinearFilter`.

**format**  
number

The texture format.

Default is `RGBAFormat`.

**type**  
number

The texture type.

Default is `UnsignedByteType`.

**internalFormat**  
string

The texture's internal format.

Default is `null`.

**wrapS**  
number

The texture's uv wrapping mode.

Default is `ClampToEdgeWrapping`.

**wrapT**  
number

The texture's uv wrapping mode.

Default is `ClampToEdgeWrapping`.

**anisotropy**  
number

The texture's anisotropy value.

Default is `1`.

**colorSpace**  
string

The texture's color space.

Default is `NoColorSpace`.

**depthBuffer**  
boolean

Whether to allocate a depth buffer or not.

Default is `true`.

**stencilBuffer**  
boolean

Whether to allocate a stencil buffer or not.

Default is `false`.

**resolveColorBuffer**  
boolean

Whether to resolve the color buffer or not. Only relevant for multisampled render targets.

Default is `true`.

**resolveDepthBuffer**  
boolean

Whether to resolve the depth buffer or not. Only relevant for multisampled render targets.

Default is `true`.

**resolveStencilBuffer**  
boolean

Whether to resolve the stencil buffer or not. Only relevant for multisampled render targets.

Default is `true`.

**storeMultisampledColorBuffer**  
boolean

Whether to store the multisampled color buffer or not. Setting to `false` saves memory bandwidth when the multisampled data are not needed after a render pass.

Default is `true`.

**storeMultisampledDepthBuffer**  
boolean

Whether to store the multisampled depth buffer or not. Setting to `false` saves memory bandwidth when the multisampled data are not needed after a render pass.

Default is `true`.

**storeMultisampledStencilBuffer**  
boolean

Whether to store the multisampled stencil buffer or not. Setting to `false` saves memory bandwidth when the multisampled data are not needed after a render pass.

Default is `true`.

**depthTexture**  
[Texture](Texture.md)

Reference to a depth texture.

Default is `null`.

**samples**  
number

The MSAA samples count.

Default is `0`.

**count**  
number

Defines the number of color attachments. Use `0` for a depth-only render target (WebGPURenderer).

Default is `1`.

**depth**  
number

The texture depth.

Default is `1`.

**multiview**  
boolean

Whether this target is used for multiview rendering (WebGL OVR\_multiview2 extension).

Default is `false`.

**useArrayDepthTexture**  
boolean

Whether to create the depth texture as an array texture for per-layer depth testing. This is separate from multiview so layered render targets can use array depth without the multiview extension.

Default is `false`.

<a id="Source"></a>

## Source

[src/core/RenderTarget.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/RenderTarget.js)
