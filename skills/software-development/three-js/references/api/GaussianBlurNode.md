> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GaussianBlurNode.html.md) · [API online](https://threejs.org/docs/pages/GaussianBlurNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="GaussianBlurNode"></a>

# GaussianBlurNode

Post processing node for creating a gaussian blur effect.

<a id="Import"></a>

## Import

GaussianBlurNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { gaussianBlur, premultipliedGaussianBlur } from 'three/addons/tsl/display/GaussianBlurNode.js';
```

<a id="Constructor"></a>

## Constructor

### new GaussianBlurNode( textureNode : TextureNode, directionNode : Node.<(vec2|float)>, sigma : number, options : Object )

Constructs a new gaussian blur node.

**textureNode**

The texture node that represents the input of the effect.

**directionNode**

Defines the direction and radius of the blur.

Default is `null`.

**sigma**

Controls the kernel of the blur filter. Higher values mean a wider blur radius.

Default is `4`.

**options**

Additional options for the gaussian blur effect.

Default is `{}`.

**premultipliedAlpha**

Whether to use premultiplied alpha for the blur effect.

Default is `false`.

**resolutionScale**

The resolution of the effect. 0.5 means half the resolution of the texture node.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="directionNode"></a>

### .directionNode : Node.<(vec2|float)>

Defines the direction and radius of the blur.

<a id="isGaussianBlurNode"></a>

### .isGaussianBlurNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="premultipliedAlpha"></a>

### .premultipliedAlpha : boolean

Whether the effect should use premultiplied alpha or not. Set this to `true` if you are going to blur texture input with transparency.

Default is `false`.

<a id="resolution"></a>

### .resolution : Vector2

The resolution scale.

Default is `{(1,1)}`.

**Deprecated:** Yes

<a id="resolutionScale"></a>

### .resolutionScale : number

The resolution scale.

Default is `(1)`.

<a id="sigma"></a>

### .sigma : number

Controls the kernel of the blur filter. Higher values mean a wider blur radius.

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

Sets the size of the effect.

**width**

The width of the effect.

**height**

The height of the effect.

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

[examples/jsm/tsl/display/GaussianBlurNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/GaussianBlurNode.js)
