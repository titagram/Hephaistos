> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ProjectorLightNode.html.md) · [API online](https://threejs.org/docs/pages/ProjectorLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode → SpotLightNode →*

<a id="ProjectorLightNode"></a>

# ProjectorLightNode

An implementation of a projector light node.

<a id="Constructor"></a>

## Constructor

### new ProjectorLightNode()

<a id="Methods"></a>

## Methods

<a id="getSpotAttenuation"></a>

### .getSpotAttenuation( builder : NodeBuilder ) : Node.<float>

Overwrites the default implementation to compute projection attenuation.

**builder**

The node builder.

**Overrides:** [SpotLightNode#getSpotAttenuation](SpotLightNode.md#getSpotAttenuation)

**Returns:** The spot attenuation.

<a id="Source"></a>

## Source

[src/nodes/lighting/ProjectorLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/ProjectorLightNode.js)
