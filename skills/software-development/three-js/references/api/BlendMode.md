> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BlendMode.html.md) · [API online](https://threejs.org/docs/pages/BlendMode.html)

<a id="BlendMode"></a>

# BlendMode

Represents blending configuration.

This class encapsulates all blending-related properties that control how a material's colors are combined with the colors already in the frame buffer.

<a id="Constructor"></a>

## Constructor

### new BlendMode( blending : NoBlending | NormalBlending | AdditiveBlending | SubtractiveBlending | MultiplyBlending | CustomBlending | MaterialBlending )

Constructs a new blending configuration.

**blending**

The blending mode.

Default is `NormalBlending`.

<a id="Properties"></a>

## Properties

<a id="blendDst"></a>

### .blendDst : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending destination factor.

This determines how the destination (existing) fragment color in the frame buffer is factored before being combined with the source (incoming) fragment color.

Default is `OneMinusSrcAlphaFactor`.

<a id="blendDstAlpha"></a>

### .blendDstAlpha : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending destination alpha factor.

When set, this allows separate control of the alpha channel's destination blending factor. If `null`, [BlendMode#blendDst](#blendDst) is used for the alpha channel as well.

Default is `null`.

<a id="blendEquation"></a>

### .blendEquation : AddEquation | SubtractEquation | ReverseSubtractEquation | MinEquation | MaxEquation

Defines the blending equation.

This determines how the source and destination colors are combined.

Default is `AddEquation`.

<a id="blendEquationAlpha"></a>

### .blendEquationAlpha : AddEquation | SubtractEquation | ReverseSubtractEquation | MinEquation | MaxEquation

Defines the blending equation of the alpha channel.

When set, this allows separate control of the alpha channel's blending equation. If `null`, [BlendMode#blendEquation](#blendEquation) is used for the alpha channel as well.

Default is `null`.

<a id="blendSrc"></a>

### .blendSrc : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending source factor.

This determines how the source (incoming) fragment color is factored before being added to the destination (existing) fragment color in the frame buffer.

Default is `SrcAlphaFactor`.

<a id="blendSrcAlpha"></a>

### .blendSrcAlpha : ZeroFactor | OneFactor | SrcColorFactor | OneMinusSrcColorFactor | SrcAlphaFactor | OneMinusSrcAlphaFactor | DstAlphaFactor | OneMinusDstAlphaFactor | DstColorFactor | OneMinusDstColorFactor | SrcAlphaSaturateFactor | ConstantColorFactor | OneMinusConstantColorFactor | ConstantAlphaFactor | OneMinusConstantAlphaFactor

Defines the blending source alpha factor.

When set, this allows separate control of the alpha channel's source blending factor. If `null`, [BlendMode#blendSrc](#blendSrc) is used for the alpha channel as well.

Default is `null`.

<a id="blending"></a>

### .blending : NoBlending | NormalBlending | AdditiveBlending | SubtractiveBlending | MultiplyBlending | CustomBlending | MaterialBlending

Defines the blending type.

It must be set to `CustomBlending` if custom blending properties like [BlendMode#blendSrc](#blendSrc), [BlendMode#blendDst](#blendDst) or [BlendMode#blendEquation](#blendEquation) should have any effect.

Default is `NormalBlending`.

<a id="premultiplyAlpha"></a>

### .premultiplyAlpha : boolean

Defines whether to premultiply the alpha (transparency) value.

If `true`, the RGB color of the texture or material is multiplied by its alpha value. This is useful for transparent textures/materials where the color data should already include the transparency information.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : BlendMode

Returns a clone of this blending configuration.

**Returns:** A new Blending instance with the same properties.

<a id="copy"></a>

### .copy( source : BlendMode ) : BlendMode

Copies the blending properties from the given source to this instance.

**source**

The blending configuration to copy from.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/renderers/common/BlendMode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/BlendMode.js)
