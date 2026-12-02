> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshPhysicalNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshPhysicalNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial → MeshStandardNodeMaterial →*

<a id="MeshPhysicalNodeMaterial"></a>

# MeshPhysicalNodeMaterial

Node material version of [MeshPhysicalMaterial](MeshPhysicalMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshPhysicalNodeMaterial( parameters : Object )

Constructs a new mesh physical node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="anisotropyNode"></a>

### .anisotropyNode : Node.<float>

The anisotropy of physical materials is by default inferred from the `anisotropy` property. This node property allows to overwrite the default and define the anisotropy with a node instead.

If you don't want to overwrite the anisotropy but modify the existing value instead, use [materialAnisotropy](TSL.md#materialAnisotropy).

Default is `null`.

<a id="attenuationColorNode"></a>

### .attenuationColorNode : Node.<vec3>

The attenuation color of physical materials is by default inferred from the `attenuationColor` property. This node property allows to overwrite the default and define the attenuation color with a node instead.

If you don't want to overwrite the attenuation color but modify the existing value instead, use [materialAttenuationColor](TSL.md#materialAttenuationColor).

Default is `null`.

<a id="attenuationDistanceNode"></a>

### .attenuationDistanceNode : Node.<float>

The attenuation distance of physical materials is by default inferred from the `attenuationDistance` property. This node property allows to overwrite the default and define the attenuation distance with a node instead.

If you don't want to overwrite the attenuation distance but modify the existing value instead, use [materialAttenuationDistance](TSL.md#materialAttenuationDistance).

Default is `null`.

<a id="clearcoatNode"></a>

### .clearcoatNode : Node.<float>

The clearcoat of physical materials is by default inferred from the `clearcoat` and `clearcoatMap` properties. This node property allows to overwrite the default and define the clearcoat with a node instead.

If you don't want to overwrite the clearcoat but modify the existing value instead, use [materialClearcoat](TSL.md#materialClearcoat).

Default is `null`.

<a id="clearcoatNormalNode"></a>

### .clearcoatNormalNode : Node.<vec3>

The clearcoat normal of physical materials is by default inferred from the `clearcoatNormalMap` property. This node property allows to overwrite the default and define the clearcoat normal with a node instead.

If you don't want to overwrite the clearcoat normal but modify the existing value instead, use [materialClearcoatNormal](TSL.md#materialClearcoatNormal).

Default is `null`.

<a id="clearcoatRoughnessNode"></a>

### .clearcoatRoughnessNode : Node.<float>

The clearcoat roughness of physical materials is by default inferred from the `clearcoatRoughness` and `clearcoatRoughnessMap` properties. This node property allows to overwrite the default and define the clearcoat roughness with a node instead.

If you don't want to overwrite the clearcoat roughness but modify the existing value instead, use [materialClearcoatRoughness](TSL.md#materialClearcoatRoughness).

Default is `null`.

<a id="diffuseRoughnessNode"></a>

### .diffuseRoughnessNode : Node.<float>

The diffuse roughness of physical materials is by default inferred from the `diffuseRoughness` and `diffuseRoughnessMap` properties. This node property allows to overwrite the default and define the diffuse roughness with a node instead.

If you don't want to overwrite the diffuse roughness but modify the existing value instead, use [materialDiffuseRoughness](TSL.md#materialDiffuseRoughness).

Default is `null`.

<a id="dispersionNode"></a>

### .dispersionNode : Node.<float>

The dispersion of physical materials is by default inferred from the `dispersion` property. This node property allows to overwrite the default and define the dispersion with a node instead.

If you don't want to overwrite the dispersion but modify the existing value instead, use [materialDispersion](TSL.md#materialDispersion).

Default is `null`.

<a id="iorNode"></a>

### .iorNode : Node.<float>

The ior of physical materials is by default inferred from the `ior` property. This node property allows to overwrite the default and define the ior with a node instead.

If you don't want to overwrite the ior but modify the existing value instead, use [materialIOR](TSL.md#materialIOR).

Default is `null`.

<a id="iridescenceIORNode"></a>

### .iridescenceIORNode : Node.<float>

The iridescence IOR of physical materials is by default inferred from the `iridescenceIOR` property. This node property allows to overwrite the default and define the iridescence IOR with a node instead.

If you don't want to overwrite the iridescence IOR but modify the existing value instead, use [materialIridescenceIOR](TSL.md#materialIridescenceIOR).

Default is `null`.

<a id="iridescenceNode"></a>

### .iridescenceNode : Node.<float>

The iridescence of physical materials is by default inferred from the `iridescence` property. This node property allows to overwrite the default and define the iridescence with a node instead.

If you don't want to overwrite the iridescence but modify the existing value instead, use [materialIridescence](TSL.md#materialIridescence).

Default is `null`.

<a id="iridescenceThicknessNode"></a>

### .iridescenceThicknessNode : Node.<float>

The iridescence thickness of physical materials is by default inferred from the `iridescenceThicknessMinimum`, `iridescenceThicknessMaximum` and `iridescenceThicknessMap` properties. This node property allows to overwrite the default and define the iridescence thickness with a node instead.

If you don't want to overwrite the iridescence thickness but modify the existing value instead, use [materialIridescenceThickness](TSL.md#materialIridescenceThickness).

Default is `null`.

<a id="isMeshPhysicalNodeMaterial"></a>

### .isMeshPhysicalNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="retroreflectivityNode"></a>

### .retroreflectivityNode : Node.<float>

The retroreflective strength of physical materials is by default inferred from the `retroreflectivity` property. This node property allows to overwrite the default and define the retroreflective strength with a node instead.

If you don't want to overwrite the retroreflective strength but modify the existing value instead, use [materialRetroreflectivity](TSL.md#materialRetroreflectivity).

Default is `null`.

<a id="sheenNode"></a>

### .sheenNode : Node.<vec3>

The sheen of physical materials is by default inferred from the `sheen`, `sheenColor` and `sheenColorMap` properties. This node property allows to overwrite the default and define the sheen with a node instead.

If you don't want to overwrite the sheen but modify the existing value instead, use [materialSheen](TSL.md#materialSheen).

Default is `null`.

<a id="sheenRoughnessNode"></a>

### .sheenRoughnessNode : Node.<float>

The sheen roughness of physical materials is by default inferred from the `sheenRoughness` and `sheenRoughnessMap` properties. This node property allows to overwrite the default and define the sheen roughness with a node instead.

If you don't want to overwrite the sheen roughness but modify the existing value instead, use [materialSheenRoughness](TSL.md#materialSheenRoughness).

Default is `null`.

<a id="specularColorNode"></a>

### .specularColorNode : Node.<vec3>

The specular color of physical materials is by default inferred from the `specularColor` and `specularColorMap` properties. This node property allows to overwrite the default and define the specular color with a node instead.

If you don't want to overwrite the specular color but modify the existing value instead, use [materialSpecularColor](TSL.md#materialSpecularColor).

Default is `null`.

<a id="specularIntensityNode"></a>

### .specularIntensityNode : Node.<float>

The specular intensity of physical materials is by default inferred from the `specularIntensity` and `specularIntensityMap` properties. This node property allows to overwrite the default and define the specular intensity with a node instead.

If you don't want to overwrite the specular intensity but modify the existing value instead, use [materialSpecularIntensity](TSL.md#materialSpecularIntensity).

Default is `null`.

<a id="thicknessNode"></a>

### .thicknessNode : Node.<float>

The thickness of physical materials is by default inferred from the `thickness` and `thicknessMap` properties. This node property allows to overwrite the default and define the thickness with a node instead.

If you don't want to overwrite the thickness but modify the existing value instead, use [materialThickness](TSL.md#materialThickness).

Default is `null`.

<a id="transmissionNode"></a>

### .transmissionNode : Node.<float>

The transmission of physical materials is by default inferred from the `transmission` and `transmissionMap` properties. This node property allows to overwrite the default and define the transmission with a node instead.

If you don't want to overwrite the transmission but modify the existing value instead, use [materialTransmission](TSL.md#materialTransmission).

Default is `null`.

<a id="useAnisotropy"></a>

### .useAnisotropy : boolean

Whether the lighting model should use anisotropy or not.

Default is `true`.

<a id="useClearcoat"></a>

### .useClearcoat : boolean

Whether the lighting model should use clearcoat or not.

Default is `true`.

<a id="useDiffuseRoughness"></a>

### .useDiffuseRoughness : boolean

Whether the lighting model should use EON rough diffuse reflection or not.

Default is `false`.

<a id="useDispersion"></a>

### .useDispersion : boolean

Whether the lighting model should use dispersion or not.

Default is `true`.

<a id="useIridescence"></a>

### .useIridescence : boolean

Whether the lighting model should use iridescence or not.

Default is `true`.

<a id="useRetroreflection"></a>

### .useRetroreflection : boolean

Whether the lighting model should use retroreflection or not.

Default is `true`.

<a id="useSheen"></a>

### .useSheen : boolean

Whether the lighting model should use sheen or not.

Default is `true`.

<a id="useTransmission"></a>

### .useTransmission : boolean

Whether the lighting model should use transmission or not.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="setupClearcoatNormal"></a>

### .setupClearcoatNormal() : Node.<vec3>

Setups the clearcoat normal node.

**Returns:** The clearcoat normal.

<a id="setupLightingModel"></a>

### .setupLightingModel() : PhysicalLightingModel

Setups the lighting model.

**Overrides:** [MeshStandardNodeMaterial#setupLightingModel](MeshStandardNodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="setupSpecular"></a>

### .setupSpecular()

Setups the specular related node variables.

**Overrides:** [MeshStandardNodeMaterial#setupSpecular](MeshStandardNodeMaterial.md#setupSpecular)

<a id="setupVariants"></a>

### .setupVariants( builder : NodeBuilder )

Setups the physical specific node variables.

**builder**

The current node builder.

**Overrides:** [MeshStandardNodeMaterial#setupVariants](MeshStandardNodeMaterial.md#setupVariants)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshPhysicalNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshPhysicalNodeMaterial.js)
