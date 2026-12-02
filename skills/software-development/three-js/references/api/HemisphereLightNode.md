> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HemisphereLightNode.html.md) · [API online](https://threejs.org/docs/pages/HemisphereLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="HemisphereLightNode"></a>

# HemisphereLightNode

Module for representing hemisphere lights as nodes.

<a id="Constructor"></a>

## Constructor

### new HemisphereLightNode( light : HemisphereLight )

Constructs a new hemisphere light node.

**light**

The hemisphere light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="groundColorNode"></a>

### .groundColorNode : UniformNode.<vec3>

Uniform node representing the light's ground color.

<a id="lightDirectionNode"></a>

### .lightDirectionNode : Node.<vec3>

A node representing the light's direction.

<a id="lightPositionNode"></a>

### .lightPositionNode : UniformNode.<vec3>

Uniform node representing the light's position.

<a id="Methods"></a>

## Methods

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to updated hemisphere light specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [AnalyticLightNode#update](AnalyticLightNode.md#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/HemisphereLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/HemisphereLightNode.js)
