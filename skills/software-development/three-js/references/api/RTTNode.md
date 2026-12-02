> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RTTNode.html.md) · [API online](https://threejs.org/docs/pages/RTTNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="RTTNode"></a>

# RTTNode

`RTTNode` takes another node and uses it with a `QuadMesh` to render into a texture (RTT). This module is especially relevant in context of post processing where certain nodes require texture input for their effects. With the helper function `convertToTexture()` which is based on this module, the node system can automatically ensure texture input if required.

<a id="Constructor"></a>

## Constructor

### new RTTNode( node : Node, width : number, height : number, options : Object )

Constructs a new RTT node.

**node**

The node to render a texture with.

**width**

The width of the internal render target. If no width is applied, the render target is automatically resized.

Default is `null`.

**height**

The height of the internal render target.

Default is `null`.

**options**

The options for the internal render target.

Default is `{}`.

**type**

The texture type.

Default is `HalfFloatType`.

**autoUpdate**

Whether the texture should automatically be updated or not.

Default is `true`.

**resolutionScale**

The resolution scale.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="autoResize"></a>

### .autoResize : boolean (readonly)

Whether the internal render target should automatically be resized or not.

Default is `true`.

<a id="autoUpdate"></a>

### .autoUpdate : boolean

Whether the texture should automatically be updated or not.

Default is `true`.

<a id="height"></a>

### .height : number

The height of the internal render target.

Default is `null`.

<a id="isRTTNode"></a>

### .isRTTNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : Node

The node to render a texture with.

<a id="renderTarget"></a>

### .renderTarget : RenderTarget

The render target

<a id="textureNeedsUpdate"></a>

### .textureNeedsUpdate : boolean

Whether the texture requires an update or not.

Default is `true`.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node updates the texture once per frame in its [RTTNode#updateBefore](#updateBefore) method.

Default is `'frame'`.

**Overrides:** [TextureNode#updateBeforeType](https://threejs.org/docs/pages/TextureNode.html#updateBeforeType)

### .value

Overwritten since the value is defined by the internal render target.

**Overrides:** [TextureNode#value](TextureNode.md#value)

### .value : Texture

The texture of the internal render target.

**Overrides:** [TextureNode#value](TextureNode.md#value)

<a id="width"></a>

### .width : number

The width of the internal render target. If not width is applied, the render target is automatically resized.

Default is `null`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. Should be called when the node is no longer in use.

**Overrides:** [TextureNode#dispose](https://threejs.org/docs/pages/TextureNode.html#dispose)

<a id="getResolutionScale"></a>

### .getResolutionScale() : number

Gets the resolution scale.

**Returns:** The resolution scale.

<a id="setResolutionScale"></a>

### .setResolutionScale( resolutionScale : number ) : RTTNode

Sets the resolution scale. The resolution scale is a factor that is multiplied with the renderer's width and height.

**resolutionScale**

The resolution scale to set. A value of `1` means full resolution.

**Returns:** A reference to this node.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the internal render target.

**width**

The width to set.

**height**

The height to set.

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

Renders the node's output into the internal render target before the main render pass. Handles automatic resizing of the render target when `autoResize` is enabled, and skips rendering if neither `textureNeedsUpdate` nor `autoUpdate` is true.

**frame**

The current node frame, providing access to the renderer and other frame data.

**Overrides:** [TextureNode#updateBefore](https://threejs.org/docs/pages/TextureNode.html#updateBefore)

<a id="Source"></a>

## Source

[src/nodes/utils/RTTNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/RTTNode.js)
