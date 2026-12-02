> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ToonOutlinePassNode.html.md) · [API online](https://threejs.org/docs/pages/ToonOutlinePassNode.html)

*Inheritance: EventDispatcher → Node → PassNode →*

<a id="ToonOutlinePassNode"></a>

# ToonOutlinePassNode

Represents a render pass for producing a toon outline effect on compatible objects. Only 3D objects with materials of type `MeshToonMaterial` and `MeshToonNodeMaterial` will receive the outline.

## Code Example

```js
const postProcessing = new RenderPipeline( renderer );
const scenePass = toonOutlinePass( scene, camera );
postProcessing.outputNode = scenePass;
```

<a id="Constructor"></a>

## Constructor

### new ToonOutlinePassNode( scene : Scene, camera : Camera, colorNode : Node, thicknessNode : Node, alphaNode : Node )

Constructs a new outline pass node.

**scene**

A reference to the scene.

**camera**

A reference to the camera.

**colorNode**

Defines the outline's color.

**thicknessNode**

Defines the outline's thickness.

**alphaNode**

Defines the outline's alpha.

<a id="Properties"></a>

## Properties

<a id="alphaNode"></a>

### .alphaNode : Node

Defines the outline's alpha.

<a id="colorNode"></a>

### .colorNode : Node

Defines the outline's color.

<a id="name"></a>

### .name : string

The name of this pass.

Default is `'Outline Pass'`.

**Overrides:** [PassNode#name](https://threejs.org/docs/pages/PassNode.html#name)

<a id="thicknessNode"></a>

### .thicknessNode : Node

Defines the outline's thickness.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. Should be called when the node is no longer in use.

**Overrides:** [PassNode#dispose](PassNode.md#dispose)

<a id="Source"></a>

## Source

[src/nodes/display/ToonOutlinePassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ToonOutlinePassNode.js)
