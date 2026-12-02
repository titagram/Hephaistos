> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Material.html.md) · [API online](https://threejs.org/docs/pages/Material.html)

*Inheritance: EventDispatcher →*

<a id="Material"></a>

# Material

Abstract base class for materials.

Materials define the appearance of renderable 3D objects.

<a id="Constructor"></a>

## Constructor

### new Material() (abstract)

Constructs a new material.

<a id="Properties"></a>

## Properties

<a id="allowOverride"></a>

### .allowOverride : boolean

Whether it's possible to override the material with [Scene#overrideMaterial](Scene.md#overrideMaterial) or not.

Default is `true`.

<a id="alphaHash"></a>

### .alphaHash : boolean

Enables alpha hashed transparency, an alternative to [Material#transparent](#transparent) or [Material#alphaTest](#alphaTest). The material will not be rendered if opacity is lower than a random threshold. Randomization introduces some grain or noise, but approximates alpha blending without the associated problems of sorting. Using TAA can reduce the resulting noise.

Default is `false`.

<a id="alphaTest"></a>

### .alphaTest : number (readonly)

Sets the alpha value to be used when running an alpha test. The material will not be rendered if the opacity is lower than this value.

Default is `0`.

<a id="alphaToCoverage"></a>

### .alphaToCoverage : boolean

Whether alpha to coverage should be enabled or not. Can only be used with MSAA-enabled contexts (meaning when the renderer was created with _antialias_ parameter set to `true`). Enabling this will smooth aliasing on clip plane edges and alphaTest-clipped edges.

Default is `false`.

<a id="blendAlpha"></a>

### .blendAlpha : number

Represents the alpha value of the constant blend color.

This property has only an effect when using custom blending with `ConstantAlpha` or `OneMinusConstantAlpha`.

Default is `0`.

<a id="blendColor"></a>

### .blendColor : Color

Represents the RGB values of the constant blend color.

This property has only an effect when using custom blending with `ConstantColor` or `OneMinusConstantColor`.

Default is `(0,0,0)`.

<a id="blendDst"></a>

### .blendDst : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending destination factor.

Default is `OneMinusSrcAlphaFactor`.

<a id="blendDstAlpha"></a>

### .blendDstAlpha : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending destination alpha factor.

Default is `null`.

<a id="blendEquation"></a>

### .blendEquation : AddEquation | SubtractEquation | ReverseSubtractEquation | MinEquation | MaxEquation

Defines the blending equation.

Default is `AddEquation`.

<a id="blendEquationAlpha"></a>

### .blendEquationAlpha : AddEquation | SubtractEquation | ReverseSubtractEquation | MinEquation | MaxEquation

Defines the blending equation of the alpha channel.

Default is `null`.

<a id="blendSrc"></a>

### .blendSrc : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending source factor.

Default is `SrcAlphaFactor`.

<a id="blendSrcAlpha"></a>

### .blendSrcAlpha : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending source alpha factor.

Default is `null`.

<a id="blending"></a>

### .blending : NoBlending | NormalBlending | AdditiveBlending | SubtractiveBlending | MultiplyBlending | CustomBlending

Defines the blending type of the material.

It must be set to `CustomBlending` if custom blending properties like [Material#blendSrc](#blendSrc), [Material#blendDst](#blendDst) or [Material#blendEquation](#blendEquation) should have any effect.

Default is `NormalBlending`.

<a id="clipIntersection"></a>

### .clipIntersection : boolean

Changes the behavior of clipping planes so that only their intersection is clipped, rather than their union.

Default is `false`.

<a id="clipShadows"></a>

### .clipShadows : boolean

Defines whether to clip shadows according to the clipping planes specified on this material.

Default is `false`.

<a id="clippingPlanes"></a>

### .clippingPlanes : Array.<Plane>

User-defined clipping planes specified as THREE.Plane objects in world space. These planes apply to the objects this material is attached to. Points in space whose signed distance to the plane is negative are clipped (not rendered). This requires [WebGLRenderer#localClippingEnabled](WebGLRenderer.md#localClippingEnabled) to be `true`.

Default is `null`.

<a id="colorWrite"></a>

### .colorWrite : boolean

Whether to render the material's color.

This can be used in conjunction with Object3D#renderOder to create invisible objects that occlude other objects.

Default is `true`.

<a id="depthFunc"></a>

### .depthFunc : NeverDepth | AlwaysDepth | LessDepth | LessEqualDepth | EqualDepth | GreaterEqualDepth | GreaterDepth | NotEqualDepth

Defines the depth function.

Default is `LessEqualDepth`.

<a id="depthTest"></a>

### .depthTest : boolean

Whether to have depth test enabled when rendering this material. When the depth test is disabled, the depth write will also be implicitly disabled.

Default is `true`.

<a id="depthWrite"></a>

### .depthWrite : boolean

Whether rendering this material has any effect on the depth buffer.

When drawing 2D overlays it can be useful to disable the depth writing in order to layer several things together without creating z-index artifacts.

Default is `true`.

<a id="dithering"></a>

### .dithering : boolean

Whether to apply dithering to the color to remove the appearance of banding.

Default is `false`.

<a id="forceSinglePass"></a>

### .forceSinglePass : boolean

Whether double-sided, transparent objects should be rendered with a single pass or not.

The engine renders double-sided, transparent objects with two draw calls (back faces first, then front faces) to mitigate transparency artifacts. There are scenarios however where this approach produces no quality gains but still doubles draw calls e.g. when rendering flat vegetation like grass sprites. In these cases, set the `forceSinglePass` flag to `true` to disable the two pass rendering to avoid performance issues.

Default is `false`.

<a id="id"></a>

### .id : number (readonly)

The ID of the material.

<a id="isMaterial"></a>

### .isMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the material.

<a id="needsUpdate"></a>

### .needsUpdate : boolean

Setting this property to `true` indicates the engine the material needs to be recompiled.

Default is `false`.

<a id="opacity"></a>

### .opacity : number

Defines how transparent the material is. A value of `0.0` indicates fully transparent, `1.0` is fully opaque.

If the [Material#transparent](#transparent) is not set to `true`, the material will remain fully opaque and this value will only affect its color.

Default is `1`.

<a id="polygonOffset"></a>

### .polygonOffset : boolean

Whether to use polygon offset or not. When enabled, each fragment's depth value will be offset after it is interpolated from the depth values of the appropriate vertices. The offset is added before the depth test is performed and before the value is written into the depth buffer.

Can be useful for rendering hidden-line images, for applying decals to surfaces, and for rendering solids with highlighted edges.

Default is `false`.

<a id="polygonOffsetFactor"></a>

### .polygonOffsetFactor : number

Specifies a scale factor that is used to create a variable depth offset for each polygon.

Default is `0`.

<a id="polygonOffsetUnits"></a>

### .polygonOffsetUnits : number

Is multiplied by an implementation-specific value to create a constant depth offset.

Default is `0`.

<a id="precision"></a>

### .precision : 'highp' | 'mediump' | 'lowp'

Override the renderer's default precision for this material.

Default is `null`.

<a id="premultipliedAlpha"></a>

### .premultipliedAlpha : boolean

Whether to premultiply the alpha (transparency) value.

Default is `false`.

<a id="shadowSide"></a>

### .shadowSide : FrontSide | BackSide | DoubleSide

Defines which side of faces cast shadows. If `null`, the side casting shadows is determined as follows:

*   When [Material#side](#side) is set to `FrontSide`, the back side cast shadows.
*   When [Material#side](#side) is set to `BackSide`, the front side cast shadows.
*   When [Material#side](#side) is set to `DoubleSide`, both sides cast shadows.

Default is `null`.

<a id="side"></a>

### .side : FrontSide | BackSide | DoubleSide

Defines which side of faces will be rendered - front, back or both.

Default is `FrontSide`.

<a id="stencilFail"></a>

### .stencilFail : ZeroStencilOp | KeepStencilOp | ReplaceStencilOp | IncrementStencilOp | DecrementStencilOp | IncrementWrapStencilOp | DecrementWrapStencilOp | InvertStencilOp

Which stencil operation to perform when the comparison function returns `false`.

Default is `KeepStencilOp`.

<a id="stencilFunc"></a>

### .stencilFunc : NeverStencilFunc | LessStencilFunc | EqualStencilFunc | LessEqualStencilFunc | GreaterStencilFunc | NotEqualStencilFunc | GreaterEqualStencilFunc | AlwaysStencilFunc

The stencil comparison function to use.

Default is `AlwaysStencilFunc`.

<a id="stencilFuncMask"></a>

### .stencilFuncMask : number

The bit mask to use when comparing against the stencil buffer.

Default is `0xff`.

<a id="stencilRef"></a>

### .stencilRef : number

The value to use when performing stencil comparisons or stencil operations.

Default is `0`.

<a id="stencilWrite"></a>

### .stencilWrite : boolean

Whether stencil operations are performed against the stencil buffer. In order to perform writes or comparisons against the stencil buffer this value must be `true`.

Default is `false`.

<a id="stencilWriteMask"></a>

### .stencilWriteMask : number

The bit mask to use when writing to the stencil buffer.

Default is `0xff`.

<a id="stencilZFail"></a>

### .stencilZFail : ZeroStencilOp | KeepStencilOp | ReplaceStencilOp | IncrementStencilOp | DecrementStencilOp | IncrementWrapStencilOp | DecrementWrapStencilOp | InvertStencilOp

Which stencil operation to perform when the comparison function returns `true` but the depth test fails.

Default is `KeepStencilOp`.

<a id="stencilZPass"></a>

### .stencilZPass : ZeroStencilOp | KeepStencilOp | ReplaceStencilOp | IncrementStencilOp | DecrementStencilOp | IncrementWrapStencilOp | DecrementWrapStencilOp | InvertStencilOp

Which stencil operation to perform when the comparison function returns `true` and the depth test passes.

Default is `KeepStencilOp`.

<a id="toneMapped"></a>

### .toneMapped : boolean

Defines whether this material is tone mapped according to the renderer's tone mapping setting.

It is ignored when rendering to a render target or using post processing or when using `WebGPURenderer`. In all these cases, all materials are honored by tone mapping.

Default is `true`.

<a id="transparent"></a>

### .transparent : boolean

Defines whether this material is transparent. This has an effect on rendering as transparent objects need special treatment and are rendered after non-transparent objects.

When set to true, the extent to which the material is transparent is controlled by [Material#opacity](#opacity).

Default is `false`.

<a id="type"></a>

### .type : string (readonly)

The type property is used for detecting the object type in context of serialization/deserialization.

<a id="userData"></a>

### .userData : Object

An object that can be used to store custom data about the Material. It should not hold references to functions as these will not be cloned.

<a id="uuid"></a>

### .uuid : string (readonly)

The UUID of the material.

<a id="version"></a>

### .version : number (readonly)

This starts at `0` and counts how many times [Material#needsUpdate](#needsUpdate) is set to `true`.

Default is `0`.

<a id="vertexColors"></a>

### .vertexColors : boolean

If set to `true`, vertex colors should be used.

The engine supports RGB and RGBA vertex colors depending on whether a three (RGB) or four (RGBA) component color buffer attribute is used.

Default is `false`.

<a id="visible"></a>

### .visible : boolean

Defines whether 3D objects using this material are visible.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : Material

Returns a new material with copied values from this instance.

**Returns:** A clone of this instance.

<a id="copy"></a>

### .copy( source : Material ) : Material

Copies the values of the given material to this instance.

**source**

The material to copy.

**Returns:** A reference to this instance.

<a id="customProgramCacheKey"></a>

### .customProgramCacheKey() : string

In case [Material#onBeforeCompile](#onBeforeCompile) is used, this callback can be used to identify values of settings used in `onBeforeCompile()`, so three.js can reuse a cached shader or recompile the shader for this material as needed.

This method can only be used when rendering with [WebGLRenderer](WebGLRenderer.md).

**Returns:** The custom program cache key.

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

<a id="Fires"></a>

##### Fires:

*   [Material#event:dispose](https://threejs.org/docs/pages/Material.html#event:dispose)

<a id="fromJSON"></a>

### .fromJSON( json : Object, textures : Object.<string, Texture> ) : Material

Deserializes the material from the given JSON.

**json**

The JSON holding the serialized material.

**textures**

A dictionary holding textures referenced by the material.

**Returns:** A reference to this material.

<a id="onBeforeCompile"></a>

### .onBeforeCompile( shaderobject : Object, renderer : WebGLRenderer )

An optional callback that is executed immediately before the shader program is compiled. This function is called with the shader source code as a parameter. Useful for the modification of built-in materials.

This method can only be used when rendering with [WebGLRenderer](WebGLRenderer.md). The recommended approach when customizing materials is to use `WebGPURenderer` with the new Node Material system and [TSL](https://github.com/mrdoob/three.js/wiki/Three.js-Shading-Language).

**shaderobject**

The object holds the uniforms and the vertex and fragment shader source.

**renderer**

A reference to the renderer.

<a id="onBeforeRender"></a>

### .onBeforeRender( renderer : WebGLRenderer, scene : Scene, camera : Camera, geometry : BufferGeometry, object : Object3D, group : Object )

An optional callback that is executed immediately before the material is used to render a 3D object.

This method can only be used when rendering with [WebGLRenderer](WebGLRenderer.md).

**renderer**

The renderer.

**scene**

The scene.

**camera**

The camera that is used to render the scene.

**geometry**

The 3D object's geometry.

**object**

The 3D object.

**group**

The geometry group data.

<a id="setValues"></a>

### .setValues( values : Object )

This method can be used to set default values from parameter objects. It is a generic implementation so it can be used with different types of materials.

**values**

The material values to set.

<a id="toJSON"></a>

### .toJSON( meta : Object | string ) : Object

Serializes the material into JSON.

**meta**

An optional value holding meta information about the serialization.

See:

*   [ObjectLoader#parse](ObjectLoader.md#parse)

**Returns:** A JSON object representing the serialized material.

<a id="Events"></a>

## Events

### .dispose

Fires when the material has been disposed of.

<a id="Type"></a>

##### Type:

*   Object

<a id="Source"></a>

## Source

[src/materials/Material.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/Material.js)
