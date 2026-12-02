> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AONode.html.md) · [API online](https://threejs.org/docs/pages/AONode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="AONode"></a>

# AONode

A generic class that can be used by nodes which contribute ambient occlusion to the scene. E.g. an ambient occlusion map node can be used as input for this module. Used in [NodeMaterial](NodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new AONode( aoNode : Node.<float> )

Constructs a new AO node.

**aoNode**

The ambient occlusion node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="aoNode"></a>

### .aoNode : Node.<float>

The ambient occlusion node.

Default is `null`.

<a id="Source"></a>

## Source

[src/nodes/lighting/AONode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/AONode.js)
