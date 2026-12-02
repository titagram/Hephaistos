> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InspectorBase.html.md) · [API online](https://threejs.org/docs/pages/InspectorBase.html)

*Inheritance: EventDispatcher →*

<a id="InspectorBase"></a>

# InspectorBase

InspectorBase is the base class for all inspectors. Can only be used with [WebGPURenderer](WebGPURenderer.md).

<a id="Constructor"></a>

## Constructor

### new InspectorBase()

Creates a new InspectorBase.

<a id="Properties"></a>

## Properties

<a id="currentFrame"></a>

### .currentFrame : Object

The current frame being processed.

<a id="enabled"></a>

### .enabled : boolean

Indicates whether the inspector is enabled.

Default is `true`.

<a id="isRunning"></a>

### .isRunning : boolean

Indicates whether the inspector is running.

Default is `false`.

<a id="nodeFrame"></a>

### .nodeFrame

Returns the node frame for the current renderer.

<a id="Methods"></a>

## Methods

### .begin()

Called when a frame begins.

<a id="beginCompute"></a>

### .beginCompute( uid : string, computeNode : ComputeNode )

Called when a compute operation begins.

**uid**

A unique identifier for the render context.

**computeNode**

The compute node being executed.

<a id="beginRender"></a>

### .beginRender( uid : string, scene : Scene, camera : Camera, renderTarget : RenderTarget )

Called when a render operation begins.

**uid**

A unique identifier for the render context.

**scene**

The scene being rendered.

**camera**

The camera being used for rendering.

**renderTarget**

The render target, if any.

<a id="computeAsync"></a>

### .computeAsync( computeNode : ComputeNode, dispatchSizeOrCount : number | Array.<number> )

When a compute operation is performed.

**computeNode**

The compute node being executed.

**dispatchSizeOrCount**

The dispatch size or count.

<a id="copyFramebufferToTexture"></a>

### .copyFramebufferToTexture( framebufferTexture : Texture )

Called when a framebuffer copy operation is performed.

**framebufferTexture**

The texture associated with the framebuffer.

<a id="copyTextureToTexture"></a>

### .copyTextureToTexture( srcTexture : Texture, dstTexture : Texture )

Called when a texture copy operation is performed.

**srcTexture**

The source texture.

**dstTexture**

The destination texture.

### .dispose()

Frees all internal resources of the inspector.

### .finish()

Called when a frame ends.

<a id="finishCompute"></a>

### .finishCompute( uid : string, computeNode : ComputeNode )

Called when a compute operation ends.

**uid**

A unique identifier for the render context.

**computeNode**

The compute node being executed.

<a id="finishRender"></a>

### .finishRender( uid : string )

Called when an animation loop ends.

**uid**

A unique identifier for the render context.

<a id="getRenderer"></a>

### .getRenderer() : Renderer

Returns the renderer associated with this inspector.

**Returns:** The associated renderer.

<a id="inspect"></a>

### .inspect( node : Node )

Inspects a node.

**node**

The node to inspect.

<a id="setRenderer"></a>

### .setRenderer( renderer : Renderer ) : InspectorBase

Sets the renderer for this inspector.

**renderer**

The renderer to associate with this inspector.

**Returns:** This inspector instance.

<a id="Source"></a>

## Source

[src/renderers/common/InspectorBase.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/InspectorBase.js)
