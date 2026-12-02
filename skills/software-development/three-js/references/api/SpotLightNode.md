> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SpotLightNode.html.md) · [API online](https://threejs.org/docs/pages/SpotLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="SpotLightNode"></a>

# SpotLightNode

Module for representing spot lights as nodes.

<a id="Constructor"></a>

## Constructor

### new SpotLightNode( light : SpotLight )

Constructs a new spot light node.

**light**

The spot light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="colorNode"></a>

### .colorNode : UniformNode.<Color>

Uniform node representing the light color.

**Overrides:** [AnalyticLightNode#colorNode](AnalyticLightNode.md#colorNode)

<a id="coneCosNode"></a>

### .coneCosNode : UniformNode.<float>

Uniform node representing the cone cosine.

<a id="cutoffDistanceNode"></a>

### .cutoffDistanceNode : UniformNode.<float>

Uniform node representing the cutoff distance.

<a id="decayExponentNode"></a>

### .decayExponentNode : UniformNode.<float>

Uniform node representing the decay exponent.

<a id="penumbraCosNode"></a>

### .penumbraCosNode : UniformNode.<float>

Uniform node representing the penumbra cosine.

<a id="Methods"></a>

## Methods

<a id="getSpotAttenuation"></a>

### .getSpotAttenuation( builder : NodeBuilder, angleCosine : Node.<float> ) : Node.<float>

Computes the spot attenuation for the given angle.

**builder**

The node builder.

**angleCosine**

The angle to compute the spot attenuation for.

**Returns:** The spot attenuation.

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to updated spot light specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [AnalyticLightNode#update](AnalyticLightNode.md#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/SpotLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/SpotLightNode.js)
