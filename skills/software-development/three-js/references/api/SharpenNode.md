> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SharpenNode.html.md) · [API online](https://threejs.org/docs/pages/SharpenNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SharpenNode"></a>

# SharpenNode

Post processing node for contrast-adaptive sharpening (RCAS).

Reference: [https://gpuopen.com/fidelityfx-superresolution/](https://gpuopen.com/fidelityfx-superresolution/).

<a id="Import"></a>

## Import

SharpenNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { sharpen } from 'three/addons/tsl/display/SharpenNode.js';
```

<a id="Constructor"></a>

## Constructor

### new SharpenNode( textureNode : TextureNode, sharpness : Node.<float>, denoise : Node.<bool> )

Constructs a new sharpen node.

**textureNode**

The texture node that represents the input of the effect.

**sharpness**

Sharpening strength. 0 = maximum sharpening, 2 = no sharpening.

Default is `0.2`.

**denoise**

Whether to attenuate sharpening in noisy areas.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="denoise"></a>

### .denoise : Node.<bool>

Whether to attenuate sharpening in noisy areas.

Default is `false`.

<a id="isSharpenNode"></a>

### .isSharpenNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="sharpness"></a>

### .sharpness : Node.<float>

Sharpening strength. 0 = maximum, 2 = none.

Default is `0.2`.

<a id="textureNode"></a>

### .textureNode : TextureNode

The texture node that represents the input of the effect.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node renders its effect once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the effect is no longer required.

**Overrides:** [Node#dispose](Node.md#dispose)

<a id="getTextureNode"></a>

### .getTextureNode() : PassTextureNode

Returns the result of the effect as a texture node.

**Returns:** A texture node that represents the result of the effect.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the output size of the effect.

**width**

The width in pixels.

**height**

The height in pixels.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : PassTextureNode

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to render the effect once per frame.

**frame**

The current node frame.

**Overrides:** [Node#updateBefore](Node.md#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/SharpenNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/SharpenNode.js)
