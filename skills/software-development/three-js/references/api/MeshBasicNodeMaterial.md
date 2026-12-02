> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshBasicNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshBasicNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshBasicNodeMaterial"></a>

# MeshBasicNodeMaterial

Node material version of [MeshBasicMaterial](MeshBasicMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshBasicNodeMaterial( parameters : Object )

Constructs a new mesh basic node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="isMeshBasicNodeMaterial"></a>

### .isMeshBasicNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Although the basic material is by definition unlit, we set this property to `true` since we use a lighting model to compute the outgoing light of the fragment shader.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

<a id="Methods"></a>

## Methods

<a id="setupEnvironment"></a>

### .setupEnvironment( builder : NodeBuilder ) : BasicEnvironmentNode.<vec3>

Overwritten since this type of material uses [BasicEnvironmentNode](BasicEnvironmentNode.md) to implement the default environment mapping.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupEnvironment](NodeMaterial.md#setupEnvironment)

**Returns:** The environment node.

<a id="setupLightMap"></a>

### .setupLightMap( builder : NodeBuilder ) : BasicLightMapNode.<vec3>

This method must be overwritten since light maps are evaluated with a special scaling factor for basic materials.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupLightMap](NodeMaterial.md#setupLightMap)

**Returns:** The light map node.

<a id="setupLightingModel"></a>

### .setupLightingModel() : BasicLightingModel

Setups the lighting model.

**Overrides:** [NodeMaterial#setupLightingModel](NodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="setupNormal"></a>

### .setupNormal() : Node.<vec3>

Basic materials are not affected by normal and bump maps so we return by default [normalViewGeometry](TSL.md#normalViewGeometry).

**Overrides:** [NodeMaterial#setupNormal](NodeMaterial.md#setupNormal)

**Returns:** The normal node.

<a id="setupOutgoingLight"></a>

### .setupOutgoingLight() : Node.<vec3>

The material overwrites this method because `lights` is set to `true` but we still want to return the diffuse color as the outgoing light.

**Overrides:** [NodeMaterial#setupOutgoingLight](NodeMaterial.md#setupOutgoingLight)

**Returns:** The outgoing light node.

<a id="Source"></a>

## Source

[src/materials/nodes/MeshBasicNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshBasicNodeMaterial.js)
