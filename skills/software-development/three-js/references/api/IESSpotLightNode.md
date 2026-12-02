> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IESSpotLightNode.html.md) · [API online](https://threejs.org/docs/pages/IESSpotLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode → AnalyticLightNode → SpotLightNode →*

<a id="IESSpotLightNode"></a>

# IESSpotLightNode

An IES version of the default spot light node.

<a id="Constructor"></a>

## Constructor

### new IESSpotLightNode( light : SpotLight )

Constructs a new IES spot light node.

**light**

The spot light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="_iesTextureNode"></a>

### ._iesTextureNode : TextureNode

The texture node representing the IES texture.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="getSpotAttenuation"></a>

### .getSpotAttenuation( builder : NodeBuilder, angleCosine : Node.<float> ) : Node.<float>

Overwrites the default implementation to compute an IES conform spot attenuation.

**builder**

The node builder.

**angleCosine**

The angle to compute the spot attenuation for.

**Overrides:** [SpotLightNode#getSpotAttenuation](SpotLightNode.md#getSpotAttenuation)

**Returns:** The spot attenuation.

<a id="update"></a>

### .update( frame : NodeFrame )

Overwritten to update the IES spot light texture.

**frame**

A reference to the current node frame.

**Overrides:** [SpotLightNode#update](SpotLightNode.md#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/IESSpotLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/IESSpotLightNode.js)
