> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RectAreaLightNode.html.md) · [API online](https://threejs.org/docs/pages/RectAreaLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode →*

<a id="RectAreaLightNode"></a>

# RectAreaLightNode

Module for representing rect area lights as nodes.

<a id="Constructor"></a>

## Constructor

### new RectAreaLightNode( light : RectAreaLight )

Constructs a new rect area light node.

**light**

The rect area light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="halfHeight"></a>

### .halfHeight : UniformNode.<vec3>

Uniform node representing the half height of the are light.

<a id="halfWidth"></a>

### .halfWidth : UniformNode.<vec3>

Uniform node representing the half width of the are light.

<a id="updateType"></a>

### .updateType : string

The `updateType` is set to `NodeUpdateType.RENDER` since the light's world matrix might vary per render call.

Default is `'render'`.

**Overrides:** [AnalyticLightNode#updateType](AnalyticLightNode.md#updateType)

<a id="Methods"></a>

## Methods

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to updated rect area light specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [AnalyticLightNode#update](AnalyticLightNode.md#update)

## Static Methods

<a id="setLTC"></a>

### .setLTC( ltc : RectAreaLightTexturesLib )

Used to configure the internal BRDF approximation texture data.

**ltc**

The BRDF approximation texture data.

<a id="Source"></a>

## Source

[src/nodes/lighting/RectAreaLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/RectAreaLightNode.js)
