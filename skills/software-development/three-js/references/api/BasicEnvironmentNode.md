> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BasicEnvironmentNode.html.md) · [API online](https://threejs.org/docs/pages/BasicEnvironmentNode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="BasicEnvironmentNode"></a>

# BasicEnvironmentNode

Represents a basic model for Image-based lighting (IBL). The environment is defined via environment maps in the equirectangular or cube map format. `BasicEnvironmentNode` is intended for non-PBR materials like [MeshBasicNodeMaterial](MeshBasicNodeMaterial.md) or [MeshPhongNodeMaterial](MeshPhongNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new BasicEnvironmentNode( envNode : Node )

Constructs a new basic environment node.

**envNode**

A node representing the environment.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="envNode"></a>

### .envNode : Node

A node representing the environment.

Default is `null`.

<a id="Source"></a>

## Source

[src/nodes/lighting/BasicEnvironmentNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/BasicEnvironmentNode.js)
