> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PhysicalLightingModel.html.md) · [API online](https://threejs.org/docs/pages/PhysicalLightingModel.html)

*Inheritance: LightingModel →*

<a id="PhysicalLightingModel"></a>

# PhysicalLightingModel

Represents the lighting model for a PBR material.

<a id="Constructor"></a>

## Constructor

### new PhysicalLightingModel( clearcoat : boolean, sheen : boolean, iridescence : boolean, anisotropy : boolean, transmission : boolean, dispersion : boolean, retroreflection : boolean, diffuseRoughness : boolean )

Constructs a new physical lighting model.

**clearcoat**

Whether clearcoat is supported or not.

Default is `false`.

**sheen**

Whether sheen is supported or not.

Default is `false`.

**iridescence**

Whether iridescence is supported or not.

Default is `false`.

**anisotropy**

Whether anisotropy is supported or not.

Default is `false`.

**transmission**

Whether transmission is supported or not.

Default is `false`.

**dispersion**

Whether dispersion is supported or not.

Default is `false`.

**retroreflection**

Whether retroreflection is supported or not.

Default is `false`.

**diffuseRoughness**

Whether EON rough diffuse reflection is supported or not.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="anisotropy"></a>

### .anisotropy : boolean

Whether anisotropy is supported or not.

Default is `false`.

<a id="clearcoat"></a>

### .clearcoat : boolean

Whether clearcoat is supported or not.

Default is `false`.

<a id="clearcoatRadiance"></a>

### .clearcoatRadiance : Node

The clear coat radiance.

Default is `null`.

<a id="clearcoatSpecularDirect"></a>

### .clearcoatSpecularDirect : Node

The clear coat specular direct.

Default is `null`.

<a id="clearcoatSpecularIndirect"></a>

### .clearcoatSpecularIndirect : Node

The clear coat specular indirect.

Default is `null`.

<a id="dfg"></a>

### .dfg : Node

The sampled DFG LUT value, shared by the direct and indirect lighting paths.

Default is `null`.

<a id="diffuseRoughness"></a>

### .diffuseRoughness : boolean

Whether EON rough diffuse reflection is supported or not.

Default is `false`.

<a id="dispersion"></a>

### .dispersion : boolean

Whether dispersion is supported or not.

Default is `false`.

<a id="eonDirectionalAlbedo"></a>

### .eonDirectionalAlbedo : Node

The EON directional albedo, shared by the indirect lighting paths.

Default is `null`.

<a id="iridescence"></a>

### .iridescence : boolean

Whether iridescence is supported or not.

Default is `false`.

<a id="iridescenceF0Dielectric"></a>

### .iridescenceF0Dielectric : Node

The iridescence F0 dielectric.

Default is `null`.

<a id="iridescenceF0Metallic"></a>

### .iridescenceF0Metallic : Node

The iridescence F0 metallic.

Default is `null`.

<a id="iridescenceFresnel"></a>

### .iridescenceFresnel : Node

The iridescence Fresnel.

Default is `null`.

<a id="multiScatteringCompensation"></a>

### .multiScatteringCompensation : Node

The multi-scattering energy compensation for direct lighting.

Default is `null`.

<a id="multiScatteringDielectric"></a>

### .multiScatteringDielectric : Node

The dielectric multi-scattering term, shared by the indirect lighting paths.

Default is `null`.

<a id="retroreflection"></a>

### .retroreflection : boolean

Whether retroreflection is supported or not.

Default is `false`.

<a id="sheen"></a>

### .sheen : boolean

Whether sheen is supported or not.

Default is `false`.

<a id="sheenSpecularDirect"></a>

### .sheenSpecularDirect : Node

The sheen specular direct.

Default is `null`.

<a id="sheenSpecularIndirect"></a>

### .sheenSpecularIndirect : Node

The sheen specular indirect.

Default is `null`.

<a id="singleScatteringDielectric"></a>

### .singleScatteringDielectric : Node

The dielectric single-scattering term, shared by the indirect lighting paths.

Default is `null`.

<a id="transmission"></a>

### .transmission : boolean

Whether transmission is supported or not.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="ambientOcclusion"></a>

### .ambientOcclusion( builder : NodeBuilder )

Implements the ambient occlusion term.

**builder**

The current node builder.

**Overrides:** [LightingModel#ambientOcclusion](LightingModel.md#ambientOcclusion)

<a id="direct"></a>

### .direct( lightData : Object, builder : NodeBuilder )

Implements the direct light.

**lightData**

The light data.

**builder**

The current node builder.

**Overrides:** [LightingModel#direct](LightingModel.md#direct)

<a id="directRectArea"></a>

### .directRectArea( input : Object, builder : NodeBuilder )

This method is intended for implementing the direct light term for rect area light nodes.

**input**

The input data.

**builder**

The current node builder.

**Overrides:** [LightingModel#directRectArea](LightingModel.md#directRectArea)

<a id="finish"></a>

### .finish( builder : NodeBuilder )

Used for final lighting accumulations depending on the requested features.

**builder**

The current node builder.

**Overrides:** [LightingModel#finish](LightingModel.md#finish)

<a id="indirect"></a>

### .indirect( builder : NodeBuilder )

Implements the indirect lighting.

**builder**

The current node builder.

**Overrides:** [LightingModel#indirect](LightingModel.md#indirect)

<a id="indirectDiffuse"></a>

### .indirectDiffuse( builder : NodeBuilder )

Implements the indirect diffuse term.

**builder**

The current node builder.

<a id="indirectSpecular"></a>

### .indirectSpecular( builder : NodeBuilder )

Implements the indirect specular term.

**builder**

The current node builder.

<a id="start"></a>

### .start( builder : NodeBuilder )

Depending on what features are requested, the method prepares certain node variables which are later used for lighting computations.

**builder**

The current node builder.

**Overrides:** [LightingModel#start](LightingModel.md#start)

<a id="Source"></a>

## Source

[src/nodes/functions/PhysicalLightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/PhysicalLightingModel.js)
