> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshSSSNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshSSSNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial → MeshStandardNodeMaterial → MeshPhysicalNodeMaterial →*

<a id="MeshSSSNodeMaterial"></a>

# MeshSSSNodeMaterial

This node material is an experimental extension of [MeshPhysicalNodeMaterial](MeshPhysicalNodeMaterial.md) that implements a Subsurface scattering (SSS) term.

<a id="Constructor"></a>

## Constructor

### new MeshSSSNodeMaterial( parameters : Object )

Constructs a new mesh SSS node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="thicknessAmbientNode"></a>

### .thicknessAmbientNode : Node.<float>

Represents the thickness ambient factor.

<a id="thicknessAttenuationNode"></a>

### .thicknessAttenuationNode : Node.<float>

Represents the thickness attenuation.

<a id="thicknessColorNode"></a>

### .thicknessColorNode : Node.<vec3>

Represents the thickness color.

Default is `null`.

<a id="thicknessDistortionNode"></a>

### .thicknessDistortionNode : Node.<float>

Represents the distortion factor.

<a id="thicknessPowerNode"></a>

### .thicknessPowerNode : Node.<float>

Represents the thickness power.

<a id="thicknessScaleNode"></a>

### .thicknessScaleNode : Node.<float>

Represents the thickness scale.

<a id="useSSS"></a>

### .useSSS : boolean

Whether the lighting model should use SSS or not.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="setupLightingModel"></a>

### .setupLightingModel() : SSSLightingModel

Setups the lighting model.

**Overrides:** [MeshPhysicalNodeMaterial#setupLightingModel](MeshPhysicalNodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="Source"></a>

## Source

[src/materials/nodes/MeshSSSNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshSSSNodeMaterial.js)
