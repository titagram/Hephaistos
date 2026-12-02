> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IrradianceNode.html.md) · [API online](https://threejs.org/docs/pages/IrradianceNode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="IrradianceNode"></a>

# IrradianceNode

A generic class that can be used by nodes which contribute irradiance to the scene. E.g. a light map node can be used as input for this module. Used in [NodeMaterial](NodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new IrradianceNode( node : Node.<vec3> )

Constructs a new irradiance node.

**node**

A node contributing irradiance.

<a id="Properties"></a>

## Properties

<a id="node"></a>

### .node : Node.<vec3>

A node contributing irradiance.

<a id="Source"></a>

## Source

[src/nodes/lighting/IrradianceNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/IrradianceNode.js)
