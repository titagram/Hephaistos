> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PassNode.html.md) · [API online](https://threejs.org/docs/pages/PassNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="PassNode"></a>

# PassNode

Represents a render pass (sometimes called beauty pass) in context of post processing. This pass produces a render for the given scene and camera and can provide multiple outputs via MRT for further processing.

## Code Example

```js
const postProcessing = new RenderPipeline( renderer );
const scenePass = pass( scene, camera );
postProcessing.outputNode = scenePass;
```

<a id="Constructor"></a>

## Constructor

### new PassNode( scope : 'color' | 'depth', scene : Scene, camera : Camera, options : Object )

Constructs a new pass node.

**scope**

The scope of the pass. The scope determines whether the node outputs color or depth.

**scene**

A reference to the scene.

**camera**

A reference to the camera.

**options**

Options for the internal render target.

<a id="Properties"></a>

## Properties

<a id="autoClear"></a>

### .autoClear : boolean

Whether the renderer should automatically clear before rendering the pass.

Default is `true`.

<a id="autoClearColor"></a>

### .autoClearColor : boolean

Whether the color buffer should be cleared.

Default is `true`.

<a id="autoClearDepth"></a>

### .autoClearDepth : boolean

Whether the depth buffer should be cleared.

Default is `true`.

<a id="autoClearStencil"></a>

### .autoClearStencil : boolean

Whether the stencil buffer should be cleared.

Default is `true`.

<a id="camera"></a>

### .camera : Camera

A reference to the camera.

<a id="contextNode"></a>

### .contextNode : ContextNode | null

An optional global context for the pass.

<a id="global"></a>

### .global : boolean

This flag is used for global cache.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="isPassNode"></a>

### .isPassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="opaque"></a>

### .opaque : boolean

Whether the pass is opaque.

Default is `true`.

<a id="options"></a>

### .options : Object

Options for the internal render target.

<a id="overrideMaterial"></a>

### .overrideMaterial : Material | null

An optional override material for the pass.

<a id="renderTarget"></a>

### .renderTarget : RenderTarget

The pass's render target.

<a id="scene"></a>

### .scene : Scene

A reference to the scene.

<a id="scope"></a>

### .scope : 'color' | 'depth'

The scope of the pass. The scope determines whether the node outputs color or depth.

<a id="transparent"></a>

### .transparent : boolean

Whether the pass is transparent.

Default is `true`.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node renders the scene once per frame in its [PassNode#updateBefore](https://threejs.org/docs/pages/PassNode.html#updateBefore) method.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

## Static Properties

<a id="COLOR"></a>

### .COLOR : 'color'

<a id="DEPTH"></a>

### .DEPTH : 'depth'

<a id="Methods"></a>

## Methods

<a id="compileAsync"></a>

### .compileAsync( renderer : Renderer ) : Promise (async)

Precompiles the pass.

Note that this method must be called after the pass configuration is complete. So calls like `setMRT()` and `getTextureNode()` must proceed the precompilation.

**renderer**

The renderer.

See:

*   [Renderer#compileAsync](Renderer.md#compileAsync)

**Returns:** A Promise that resolves when the compile has been finished.

### .dispose()

Frees internal resources. Should be called when the node is no longer in use.

**Overrides:** [Node#dispose](Node.md#dispose)

<a id="getLayers"></a>

### .getLayers() : Layers

Gets the current layer configuration of the pass.

**Returns:** .

<a id="getLinearDepthNode"></a>

### .getLinearDepthNode( name : string ) : Node

Returns a linear depth node of this pass.

**name**

The output name to get the linear depth node for. In most cases the default `'depth'` can be used however the parameter exists for custom depth outputs.

Default is `'depth'`.

**Returns:** The linear depth node.

<a id="getMRT"></a>

### .getMRT() : MRTNode

Returns the current MRT node.

**Returns:** The current MRT node.

<a id="getPreviousTexture"></a>

### .getPreviousTexture( name : string ) : Texture

Returns the texture holding the data of the previous frame for the given output name.

**name**

The output name to get the texture for.

**Returns:** The texture holding the data of the previous frame.

<a id="getPreviousTextureNode"></a>

### .getPreviousTextureNode( name : string ) : TextureNode

Returns the previous texture node for the given output name.

**name**

The output name to get the previous texture node for.

Default is `'output'`.

**Returns:** The previous texture node.

<a id="getResolution"></a>

### .getResolution() : number

Gets the current resolution of the pass.

**Deprecated:** since r181. Use [\`getResolutionScale()\`](#getResolutionScale) instead.

**Returns:** The current resolution. A value of `1` means full resolution.

<a id="getResolutionScale"></a>

### .getResolutionScale() : number

Gets the current resolution scale of the pass.

**Returns:** The current resolution scale. A value of `1` means full resolution.

<a id="getTexture"></a>

### .getTexture( name : string ) : Texture

Returns the texture for the given output name.

**name**

The output name to get the texture for.

**Returns:** The texture.

<a id="getTextureNode"></a>

### .getTextureNode( name : string ) : TextureNode

Returns the texture node for the given output name.

**name**

The output name to get the texture node for.

Default is `'output'`.

**Returns:** The texture node.

<a id="getViewZNode"></a>

### .getViewZNode( name : string ) : Node

Returns a viewZ node of this pass.

**name**

The output name to get the viewZ node for. In most cases the default `'depth'` can be used however the parameter exists for custom depth outputs.

Default is `'depth'`.

**Returns:** The viewZ node.

<a id="setLayers"></a>

### .setLayers( layers : Layers ) : PassNode

Sets the layer configuration that should be used when rendering the pass.

**layers**

The layers object to set.

**Returns:** A reference to this pass.

<a id="setMRT"></a>

### .setMRT( mrt : MRTNode ) : PassNode

Sets the given MRT node to setup MRT for this pass.

**mrt**

The MRT object.

**Returns:** A reference to this pass.

<a id="setResolution"></a>

### .setResolution( resolution : number ) : PassNode

Sets the resolution for the pass. The resolution is a factor that is multiplied with the renderer's width and height.

**resolution**

The resolution to set. A value of `1` means full resolution.

**Deprecated:** since r181. Use [\`setResolutionScale()\`](#setResolutionScale) instead.

**Returns:** A reference to this pass.

<a id="setResolutionScale"></a>

### .setResolutionScale( resolutionScale : number ) : PassNode

Sets the resolution scale for the pass. The resolution scale is a factor that is multiplied with the renderer's width and height.

**resolutionScale**

The resolution scale to set. A value of `1` means full resolution.

**Returns:** A reference to this pass.

<a id="setScissor"></a>

### .setScissor( x : number | Vector4, y : number, width : number, height : number )

This method allows to define the pass's scissor rectangle. By default, the scissor rectangle is kept in sync with the pass's dimensions. To reverse the process and use auto-sizing again, call the method with `null` as the single argument.

**x**

The horizontal coordinate for the lower left corner of the box in logical pixel unit. Instead of passing four arguments, the method also works with a single four-dimensional vector.

**y**

The vertical coordinate for the lower left corner of the box in logical pixel unit.

**width**

The width of the scissor box in logical pixel unit.

**height**

The height of the scissor box in logical pixel unit.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the pass's render target. Honors the pixel ratio.

**width**

The width to set.

**height**

The height to set.

<a id="setViewport"></a>

### .setViewport( x : number | Vector4, y : number, width : number, height : number )

This method allows to define the pass's viewport. By default, the viewport is kept in sync with the pass's dimensions. To reverse the process and use auto-sizing again, call the method with `null` as the single argument.

**x**

The horizontal coordinate for the lower left corner of the viewport origin in logical pixel unit.

**y**

The vertical coordinate for the lower left corner of the viewport origin in logical pixel unit.

**width**

The width of the viewport in logical pixel unit.

**height**

The height of the viewport in logical pixel unit.

<a id="toggleTexture"></a>

### .toggleTexture( name : string )

Switches current and previous textures for the given output name.

**name**

The output name.

<a id="Source"></a>

## Source

[src/nodes/display/PassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/PassNode.js)
