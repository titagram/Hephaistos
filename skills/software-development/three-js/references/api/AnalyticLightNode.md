> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnalyticLightNode.html.md) · [API online](https://threejs.org/docs/pages/AnalyticLightNode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="AnalyticLightNode"></a>

# AnalyticLightNode

Base class for analytic light nodes.

<a id="Constructor"></a>

## Constructor

### new AnalyticLightNode( light : Light )

Constructs a new analytic light node.

**light**

The light source.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="baseColorNode"></a>

### .baseColorNode : Node

This property is used to retain a reference to the original value of [AnalyticLightNode#colorNode](#colorNode). The final color node is represented by a different node when using shadows.

Default is `null`.

<a id="color"></a>

### .color : Color

The light's color value.

<a id="colorNode"></a>

### .colorNode : Node

The light's color node. Points to `colorNode` of the light source, if set. Otherwise it creates a uniform node based on [AnalyticLightNode#color](#color).

<a id="isAnalyticLightNode"></a>

### .isAnalyticLightNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="light"></a>

### .light : Light

The light source.

Default is `null`.

<a id="shadowColorNode"></a>

### .shadowColorNode : Node

Represents the light's shadow color.

Default is `null`.

<a id="shadowNode"></a>

### .shadowNode : ShadowNode

Represents the light's shadow.

Default is `null`.

<a id="updateType"></a>

### .updateType : string

Overwritten since analytic light nodes are updated once per frame.

Default is `'frame'`.

**Overrides:** [LightingNode#updateType](https://threejs.org/docs/pages/LightingNode.html#updateType)

<a id="Methods"></a>

## Methods

<a id="disposeShadow"></a>

### .disposeShadow()

Frees internal resources related to shadows.

<a id="getLightVector"></a>

### .getLightVector( builder : NodeBuilder ) : Node.<vec3>

Returns a node representing a direction vector which points from the current position in view space to the light's position in view space.

**builder**

The builder object used for setting up the light.

**Returns:** The light vector node.

<a id="setup"></a>

### .setup( builder : NodeBuilder )

Unlike most other nodes, lighting nodes do not return a output node in [Node#setup](Node.md#setup). The main purpose of lighting nodes is to configure the current [LightingModel](LightingModel.md) and/or invocate the respective interface methods.

**builder**

The current node builder.

**Overrides:** [LightingNode#setup](https://threejs.org/docs/pages/LightingNode.html#setup)

<a id="setupDirect"></a>

### .setupDirect( builder : NodeBuilder ) : Object | undefined (abstract)

Sets up the direct lighting for the analytic light node.

**builder**

The builder object used for setting up the light.

**Returns:** The direct light data (color and direction).

<a id="setupDirectRectArea"></a>

### .setupDirectRectArea( builder : NodeBuilder ) : Object | undefined (abstract)

Sets up the direct rect area lighting for the analytic light node.

**builder**

The builder object used for setting up the light.

**Returns:** The direct rect area light data.

<a id="setupShadow"></a>

### .setupShadow( builder : NodeBuilder )

Setups the shadow for this light. This method is only executed if the light cast shadows and the current build object receives shadows. It incorporates shadows into the lighting computation.

**builder**

The current node builder.

<a id="setupShadowNode"></a>

### .setupShadowNode() : ShadowNode

Setups the shadow node for this light. The method exists so concrete light classes can setup different types of shadow nodes.

**Returns:** The created shadow node.

<a id="update"></a>

### .update( frame : NodeFrame )

The update method is used to update light uniforms per frame. Potentially overwritten in concrete light nodes to update light specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [LightingNode#update](https://threejs.org/docs/pages/LightingNode.html#update)

<a id="Source"></a>

## Source

[src/nodes/lighting/AnalyticLightNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/AnalyticLightNode.js)
