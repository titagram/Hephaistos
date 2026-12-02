> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightProbeNode.html.md) · [API online](https://threejs.org/docs/pages/LightProbeNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="LightProbeNode"></a>

# LightProbeNode

Module for representing light probes as nodes.

<a id="Constructor"></a>

## Constructor

### new LightProbeNode( light : LightProbe )

Constructs a new light probe node.

**light**

The light probe.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="lightProbe"></a>

### .lightProbe : UniformArrayNode

Light probe represented as a uniform of spherical harmonics.

<a id="Methods"></a>

## Methods

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to updated light probe specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [AnalyticLightNode#update](AnalyticLightNode.md#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/LightProbeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/LightProbeNode.js)
