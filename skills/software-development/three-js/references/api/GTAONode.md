> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GTAONode.html.md) · [API online](https://threejs.org/docs/pages/GTAONode.html)

*Inheritance: EventDispatcher → Node →*

<a id="GTAONode"></a>

# GTAONode

Post processing node for applying Ground Truth Ambient Occlusion (GTAO) to a scene.

Reference: [Practical Real-Time Strategies for Accurate Indirect Occlusion](https://www.activision.com/cdn/research/Practical_Real_Time_Strategies_for_Accurate_Indirect_Occlusion_NEW%20VERSION_COLOR.pdf).

## Code Example

```js
const renderPipeline = new THREE.RenderPipeline( renderer );
// pre-pass for normals and depth
const prePass = pass( scene, camera );
prePass.setMRT( mrt( {
	output: normalView
} ) );
const prePassNormal = prePass.getTextureNode();
const prePassDepth = prePass.getTextureNode( 'depth' );
// scene pass
const scenePass = pass( scene, camera );
// ao
const aoPass = ao( prePassDepth, prePassNormal, camera );
const aoPassOutput = aoPass.getTextureNode();
// apply the ambient occlusion to the scene
scenePass.contextNode = builtinAOContext( aoPassOutput.sample( screenUV ).r );
renderPipeline.outputNode = scenePass;
```

<a id="Import"></a>

## Import

GTAONode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ao } from 'three/addons/tsl/display/GTAONode.js';
```

<a id="Constructor"></a>

## Constructor

### new GTAONode( depthNode : Node.<float>, normalNode : Node.<vec3>, camera : Camera )

Constructs a new GTAO node.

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

<a id="distanceExponent"></a>

### .distanceExponent : UniformNode.<float>

**Deprecated:** since r186. The new distance model "Quadratic Ray Stepping" does not need it anymore.

<a id="distanceFallOff"></a>

### .distanceFallOff : UniformNode.<float>

**Deprecated:** since r186. The new distance model "Quadratic Ray Stepping" does not need it anymore.

<a id="normalNode"></a>

### .normalNode : Node.<vec3>

A node that represents the scene's normals. If no normals are passed to the constructor (because MRT is not available), normals can be automatically reconstructed from depth values in the shader.

<a id="radius"></a>

### .radius : UniformNode.<float>

The radius of the ambient occlusion.

<a id="resolutionScale"></a>

### .resolutionScale : number

The resolution scale. By default the effect is rendered in full resolution for best quality but a value of `0.5` should be sufficient for most scenes.

Default is `1`.

<a id="samples"></a>

### .samples : UniformNode.<float>

How many samples are used to compute the AO. A higher value results in better quality but also in a more expensive runtime behavior.

Note: Changing this member triggers a shader recompilation.

<a id="scale"></a>

### .scale : UniformNode.<float>

The scale of the ambient occlusion.

<a id="thickness"></a>

### .thickness : UniformNode.<float>

The thickness of the ambient occlusion.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node renders its effect once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="useTemporalFiltering"></a>

### .useTemporalFiltering : boolean

Whether to use temporal filtering or not. Setting this property to `true` requires the usage of `TRAANode`. This will help to reduce noise although it introduces typical TAA artifacts like ghosting and temporal instabilities.

If setting this property to `false`, a manual denoise via `DenoiseNode` might be required.

Default is `false`.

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

[examples/jsm/tsl/display/GTAONode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/GTAONode.js)
