> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowNode.html.md) · [API online](https://threejs.org/docs/pages/ShadowNode.html)

*Inheritance: EventDispatcher → Node → ShadowBaseNode →*

<a id="ShadowNode"></a>

# ShadowNode

Represents the default shadow implementation for lighting nodes.

<a id="Constructor"></a>

## Constructor

### new ShadowNode( light : Light, shadow : LightShadow )

Constructs a new shadow node.

**light**

The shadow casting light.

**shadow**

An optional light shadow.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="depthLayer"></a>

### .depthLayer : number (readonly)

This index can be used when overriding setupRenderTarget with a RenderTarget Array to specify the depth layer.

Default is `0`.

<a id="isShadowNode"></a>

### .isShadowNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="shadow"></a>

### .shadow : LightShadow

The light shadow which defines the properties light's shadow.

Default is `null`.

<a id="shadowMap"></a>

### .shadowMap : RenderTarget

A reference to the shadow map which is a render target.

Default is `null`.

<a id="vsmMaterialHorizontal"></a>

### .vsmMaterialHorizontal : NodeMaterial

Only relevant for VSM shadows. Node material which is used to render the second VSM pass.

Default is `null`.

<a id="vsmMaterialVertical"></a>

### .vsmMaterialVertical : NodeMaterial

Only relevant for VSM shadows. Node material which is used to render the first VSM pass.

Default is `null`.

<a id="vsmShadowMapHorizontal"></a>

### .vsmShadowMapHorizontal : RenderTarget

Only relevant for VSM shadows. Render target for the second VSM render pass.

Default is `null`.

<a id="vsmShadowMapVertical"></a>

### .vsmShadowMapVertical : RenderTarget

Only relevant for VSM shadows. Render target for the first VSM render pass.

Default is `null`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the internal resources of this shadow node.

**Overrides:** [ShadowBaseNode#dispose](https://threejs.org/docs/pages/ShadowBaseNode.html#dispose)

<a id="getShadowFilterFn"></a>

### .getShadowFilterFn( type : number ) : function

Returns the shadow filtering function for the given shadow type.

**type**

The shadow type.

**Returns:** The filtering function.

<a id="renderShadow"></a>

### .renderShadow( frame : NodeFrame )

Renders the shadow. The logic of this function could be included into [ShadowNode#updateShadow](#updateShadow) however more specialized shadow nodes might require a custom shadow map rendering. By having a dedicated method, it's easier to overwrite the default behavior.

**frame**

A reference to the current node frame.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : ShaderCallNodeInternal

The implementation performs the setup of the output node. An output is only produces if shadow mapping is globally enabled in the renderer.

**builder**

A reference to the current node builder.

**Overrides:** [ShadowBaseNode#setup](https://threejs.org/docs/pages/ShadowBaseNode.html#setup)

**Returns:** The output node.

<a id="setupShadow"></a>

### .setupShadow( builder : NodeBuilder ) : Node.<vec3>

Setups the shadow output node.

**builder**

A reference to the current node builder.

**Returns:** The shadow output node.

<a id="setupShadowCoord"></a>

### .setupShadowCoord( builder : NodeBuilder, shadowPosition : Node.<vec3> ) : Node.<vec3>

Setups the shadow coordinates.

**builder**

A reference to the current node builder.

**shadowPosition**

A node representing the shadow position.

**Returns:** The shadow coordinates.

<a id="setupShadowFilter"></a>

### .setupShadowFilter( builder : NodeBuilder, inputs : Object ) : Node.<float>

Setups the shadow filtering.

**builder**

A reference to the current node builder.

**inputs**

A configuration object that defines the shadow filtering.

**filterFn**

This function defines the filtering type of the shadow map e.g. PCF.

**depthTexture**

A reference to the shadow map's texture data.

**shadowCoord**

Shadow coordinates which are used to sample from the shadow map.

**shadow**

The light shadow.

**Returns:** The result node of the shadow filtering.

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

The implementation performs the update of the shadow map if necessary.

**frame**

A reference to the current node frame.

**Overrides:** [ShadowBaseNode#updateBefore](https://threejs.org/docs/pages/ShadowBaseNode.html#updateBefore)

<a id="updateShadow"></a>

### .updateShadow( frame : NodeFrame )

Updates the shadow.

**frame**

A reference to the current node frame.

<a id="vsmPass"></a>

### .vsmPass( renderer : Renderer )

For VSM additional render passes are required.

**renderer**

A reference to the current renderer.

<a id="Source"></a>

## Source

[src/nodes/lighting/ShadowNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/ShadowNode.js)
