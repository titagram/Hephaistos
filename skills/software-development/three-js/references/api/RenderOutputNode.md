> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RenderOutputNode.html.md) · [API online](https://threejs.org/docs/pages/RenderOutputNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="RenderOutputNode"></a>

# RenderOutputNode

Normally, tone mapping and color conversion happens automatically just before outputting a pixel to the default (screen) framebuffer. In certain post processing setups this is too late because some effects such as FXAA require e.g. sRGB input. For such scenarios, `RenderOutputNode` can be used to apply tone mapping and color space conversion at an arbitrary point in the effect chain.

When applying tone mapping and color space conversion manually with this node, you have to set [RenderPipeline#outputColorTransform](RenderPipeline.md#outputColorTransform) to `false`.

## Code Example

```js
const postProcessing = new RenderPipeline( renderer );
postProcessing.outputColorTransform = false;
const scenePass = pass( scene, camera );
const outputPass = renderOutput( scenePass );
postProcessing.outputNode = outputPass;
```

<a id="Constructor"></a>

## Constructor

### new RenderOutputNode( colorNode : Node, toneMapping : number, outputColorSpace : string )

Constructs a new render output node.

**colorNode**

The color node to process.

**toneMapping**

The tone mapping type.

**outputColorSpace**

The output color space.

<a id="Properties"></a>

## Properties

<a id="colorNode"></a>

### .colorNode : Node

The color node to process.

<a id="isRenderOutputNode"></a>

### .isRenderOutputNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="outputColorSpace"></a>

### .outputColorSpace : string

The output color space.

<a id="premultipliedAlpha"></a>

### .premultipliedAlpha : boolean

Whether the color node uses premultiplied alpha. The output uses the same alpha mode.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="getToneMapping"></a>

### .getToneMapping() : number

Gets the tone mapping type.

**Returns:** The tone mapping type.

<a id="setToneMapping"></a>

### .setToneMapping( value : number ) : ToneMappingNode

Sets the tone mapping type.

**value**

The tone mapping type.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/display/RenderOutputNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/RenderOutputNode.js)
