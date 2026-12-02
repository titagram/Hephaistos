> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DenoiseNode.html.md) · [API online](https://threejs.org/docs/pages/DenoiseNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="DenoiseNode"></a>

# DenoiseNode

Post processing node for denoising data like raw screen-space ambient occlusion output. Denoise can noticeably improve the quality of ambient occlusion but also add quite some overhead to the post processing setup. It's best to make its usage optional (e.g. via graphic settings).

Reference: [https://openaccess.thecvf.com/content/WACV2021/papers/Khademi\_Self-Supervised\_Poisson-Gaussian\_Denoising\_WACV\_2021\_paper.pdf](https://openaccess.thecvf.com/content/WACV2021/papers/Khademi_Self-Supervised_Poisson-Gaussian_Denoising_WACV_2021_paper.pdf).

<a id="Import"></a>

## Import

DenoiseNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { denoise } from 'three/addons/tsl/display/DenoiseNode.js';
```

<a id="Constructor"></a>

## Constructor

### new DenoiseNode( textureNode : TextureNode, depthNode : Node.<float>, normalNode : Node.<vec3>, camera : Camera )

Constructs a new denoise node.

**textureNode**

The texture node that represents the input of the effect (e.g. AO).

**depthNode**

A node that represents the scene's depth.

**normalNode**

A node that represents the scene's normals.

**camera**

The camera the scene is rendered with.

<a id="Properties"></a>

## Properties

<a id="depthNode"></a>

### .depthNode : Node.<float>

A node that represents the scene's depth.

<a id="depthPhi"></a>

### .depthPhi : UniformNode.<float>

The depth Phi value.

<a id="index"></a>

### .index : UniformNode.<float>

The index.

<a id="lumaPhi"></a>

### .lumaPhi : UniformNode.<float>

The luma Phi value.

<a id="noiseNode"></a>

### .noiseNode : TextureNode

The node represents the internal noise texture.

<a id="normalNode"></a>

### .normalNode : Node.<vec3>

A node that represents the scene's normals. If no normals are passed to the constructor (because MRT is not available), normals can be automatically reconstructed from depth values in the shader.

<a id="normalPhi"></a>

### .normalPhi : UniformNode.<float>

The normal Phi value.

<a id="radius"></a>

### .radius : UniformNode.<float>

The radius.

<a id="textureNode"></a>

### .textureNode : TextureNode

The texture node that represents the input of the effect (e.g. AO).

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node updates its internal uniforms once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the effect is no longer required.

**Overrides:** [Node#dispose](Node.md#dispose)

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : ShaderCallNodeInternal

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to update internal uniforms once per frame.

**frame**

The current node frame.

**Overrides:** [Node#updateBefore](Node.md#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/DenoiseNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/DenoiseNode.js)
