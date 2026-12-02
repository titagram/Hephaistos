> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EnvironmentNode.html.md) · [API online](https://threejs.org/docs/pages/EnvironmentNode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="EnvironmentNode"></a>

# EnvironmentNode

Represents a physical model for Image-based lighting (IBL). The environment is defined by an equirectangular or cube texture. `EnvironmentNode` is intended for PBR materials like [MeshStandardNodeMaterial](MeshStandardNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new EnvironmentNode( envNode : Node )

Constructs a new environment node.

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

[src/nodes/lighting/EnvironmentNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/EnvironmentNode.js)
