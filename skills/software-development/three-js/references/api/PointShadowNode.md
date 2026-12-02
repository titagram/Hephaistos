> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PointShadowNode.html.md) · [API online](https://threejs.org/docs/pages/PointShadowNode.html)

*Inheritance: EventDispatcher → Node → ShadowBaseNode → ShadowNode →*

<a id="PointShadowNode"></a>

# PointShadowNode

Represents the shadow implementation for point light nodes.

<a id="Constructor"></a>

## Constructor

### new PointShadowNode( light : PointLight, shadow : PointLightShadow )

Constructs a new point shadow node.

**light**

The shadow casting point light.

**shadow**

An optional point light shadow.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="getShadowFilterFn"></a>

### .getShadowFilterFn( type : number ) : function

Overwrites the default implementation to return point light shadow specific filtering functions.

**type**

The shadow type.

**Overrides:** [ShadowNode#getShadowFilterFn](ShadowNode.md#getShadowFilterFn)

**Returns:** The filtering function.

<a id="renderShadow"></a>

### .renderShadow( frame : NodeFrame )

Overwrites the default implementation with point light specific rendering code.

**frame**

A reference to the current node frame.

**Overrides:** [ShadowNode#renderShadow](ShadowNode.md#renderShadow)

<a id="setupRenderTarget"></a>

### .setupRenderTarget( shadow : LightShadow, builder : NodeBuilder ) : Object

Overwrites the default implementation to create a CubeRenderTarget with CubeDepthTexture.

**shadow**

The light shadow object.

**builder**

A reference to the current node builder.

**Returns:** An object containing the shadow map and depth texture.

<a id="setupShadowCoord"></a>

### .setupShadowCoord( builder : NodeBuilder, shadowPosition : Node.<vec3> ) : Node.<vec3>

Overwrites the default implementation so the unaltered shadow position is used.

**builder**

A reference to the current node builder.

**shadowPosition**

A node representing the shadow position.

**Overrides:** [ShadowNode#setupShadowCoord](ShadowNode.md#setupShadowCoord)

**Returns:** The shadow coordinates.

<a id="setupShadowFilter"></a>

### .setupShadowFilter( builder : NodeBuilder, inputs : Object ) : Node.<float>

Overwrites the default implementation to only use point light specific shadow filter functions.

**builder**

A reference to the current node builder.

**inputs**

A configuration object that defines the shadow filtering.

**filterFn**

This function defines the filtering type of the shadow map e.g. PCF.

**depthTexture**

A reference to the shadow map's depth texture.

**shadowCoord**

Shadow coordinates which are used to sample from the shadow map.

**shadow**

The light shadow.

**Overrides:** [ShadowNode#setupShadowFilter](ShadowNode.md#setupShadowFilter)

**Returns:** The result node of the shadow filtering.

<a id="Source"></a>

## Source

[src/nodes/lighting/PointShadowNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/PointShadowNode.js)
