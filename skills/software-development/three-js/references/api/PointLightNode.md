> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PointLightNode.html.md) · [API online](https://threejs.org/docs/pages/PointLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="PointLightNode"></a>

# PointLightNode

Module for representing point lights as nodes.

<a id="Constructor"></a>

## Constructor

### new PointLightNode( light : PointLight )

Constructs a new point light node.

**light**

The point light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="cutoffDistanceNode"></a>

### .cutoffDistanceNode : UniformNode.<float>

Uniform node representing the cutoff distance.

<a id="decayExponentNode"></a>

### .decayExponentNode : UniformNode.<float>

Uniform node representing the decay exponent.

<a id="Methods"></a>

## Methods

<a id="setupShadowNode"></a>

### .setupShadowNode() : PointShadowNode

Overwritten to setup point light specific shadow.

**Overrides:** [AnalyticLightNode#setupShadowNode](AnalyticLightNode.md#setupShadowNode)

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to updated point light specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [AnalyticLightNode#update](AnalyticLightNode.md#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/PointLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/PointLightNode.js)
