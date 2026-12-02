> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OutlineNode.html.md) · [API online](https://threejs.org/docs/pages/OutlineNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="OutlineNode"></a>

# OutlineNode

Post processing node for rendering outlines around selected objects. The node gives you great flexibility in composing the final outline look depending on your requirements.

## Code Example

```js
const renderPipeline = new THREE.RenderPipeline( renderer );
const scenePass = pass( scene, camera );
// outline parameter
const edgeStrength = uniform( 3.0 );
const edgeGlow = uniform( 0.0 );
const edgeThickness = uniform( 1.0 );
const visibleEdgeColor = uniform( new THREE.Color( 0xffffff ) );
const hiddenEdgeColor = uniform( new THREE.Color( 0x4e3636 ) );
outlinePass = outline( scene, camera, {
	selectedObjects,
	edgeGlow,
	edgeThickness
} );
// compose custom outline
const { visibleEdge, hiddenEdge } = outlinePass;
const outlineColor = visibleEdge.mul( visibleEdgeColor ).add( hiddenEdge.mul( hiddenEdgeColor ) ).mul( edgeStrength );
renderPipeline.outputNode = outlineColor.add( scenePass );
```

<a id="Import"></a>

## Import

OutlineNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { outline } from 'three/addons/tsl/display/OutlineNode.js';
```

<a id="Constructor"></a>

## Constructor

### new OutlineNode( scene : Scene, camera : Camera, params : Object )

Constructs a new outline node.

**scene**

A reference to the scene.

**camera**

The camera the scene is rendered with.

**params**

The configuration parameters.

**selectedObjects**

An array of selected objects.

**edgeThickness**

The thickness of the edges.

Default is `float(1)`.

**edgeGlow**

Can be used for an animated glow/pulse effects.

Default is `float(0)`.

**downSampleRatio**

The downsample ratio.

Default is `2`.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera the scene is rendered with.

<a id="downSampleRatio"></a>

### .downSampleRatio : number

The downsample ratio.

Default is `2`.

<a id="edgeGlowNode"></a>

### .edgeGlowNode : Node.<float>

Can be used for an animated glow/pulse effect.

<a id="edgeThicknessNode"></a>

### .edgeThicknessNode : Node.<float>

The thickness of the edges.

<a id="hiddenEdge"></a>

### .hiddenEdge

A mask value that represents the hidden edge.

<a id="scene"></a>

### .scene : Scene

A reference to the scene.

<a id="selectedObjects"></a>

### .selectedObjects : Array.<Object3D>

An array of selected objects.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node renders its effect once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="visibleEdge"></a>

### .visibleEdge

A mask value that represents the visible edge.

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

[examples/jsm/tsl/display/OutlineNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/OutlineNode.js)
