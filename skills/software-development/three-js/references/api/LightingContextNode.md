> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightingContextNode.html.md) · [API online](https://threejs.org/docs/pages/LightingContextNode.html)

*Inheritance: EventDispatcher → Node → ContextNode →*

<a id="LightingContextNode"></a>

# LightingContextNode

`LightingContextNode` represents an extension of the [ContextNode](ContextNode.md) module by adding lighting specific context data. It represents the runtime context of [LightsNode](LightsNode.md).

<a id="Constructor"></a>

## Constructor

### new LightingContextNode( lightsNode : LightsNode, lightingModel : LightingModel, materialLightings : Array.<LightingNode>, backdropNode : Node.<vec3>, backdropAlphaNode : Node.<float> )

Constructs a new lighting context node.

**lightsNode**

The lights node.

**lightingModel**

The current lighting model.

Default is `null`.

**materialLightings**

The material lightings nodes.

**backdropNode**

A backdrop node.

Default is `null`.

**backdropAlphaNode**

A backdrop alpha node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="backdropAlphaNode"></a>

### .backdropAlphaNode : Node.<float>

A backdrop alpha node.

Default is `null`.

<a id="backdropNode"></a>

### .backdropNode : Node.<vec3>

A backdrop node.

Default is `null`.

<a id="lightingModel"></a>

### .lightingModel : LightingModel

The current lighting model.

Default is `null`.

<a id="materialLightings"></a>

### .materialLightings : Array.<LightingNode>

<a id="Methods"></a>

## Methods

<a id="getContext"></a>

### .getContext() : Object

Returns a lighting context object.

**Returns:** The lighting context object.

<a id="Source"></a>

## Source

[src/nodes/lighting/LightingContextNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/LightingContextNode.js)
