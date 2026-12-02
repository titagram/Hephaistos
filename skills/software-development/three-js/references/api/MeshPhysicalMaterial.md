> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshPhysicalMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshPhysicalMaterial.html)

*Inheritance: EventDispatcher → Material → MeshStandardMaterial →*

<a id="MeshPhysicalMaterial"></a>

# MeshPhysicalMaterial

An extension of the [MeshStandardMaterial](MeshStandardMaterial.md), providing more advanced physically-based rendering properties:

*   Anisotropy: Ability to represent the anisotropic property of materials as observable with brushed metals.
*   Clearcoat: Some materials — like car paints, carbon fiber, and wet surfaces — require a clear, reflective layer on top of another layer that may be irregular or rough. Clearcoat approximates this effect, without the need for a separate transparent surface.
*   Diffuse roughness: Produces the flatter appearance and enhanced backscattering of rough diffuse surfaces such as clay, concrete, and unpolished materials.
*   Iridescence: Allows to render the effect where hue varies depending on the viewing angle and illumination angle. This can be seen on soap bubbles, oil films, or on the wings of many insects.
*   Physically-based transparency: One limitation of [Material#opacity](Material.md#opacity) is that highly transparent materials are less reflective. Physically-based transmission provides a more realistic option for thin, transparent surfaces like glass.
*   Advanced reflectivity: More flexible reflectivity for non-metallic materials.
*   Retroreflection: Redirects specular light back toward the light source for safety materials like road markings and reflective tape.
*   Sheen: Can be used for representing cloth and fabric materials.

As a result of these complex shading features, `MeshPhysicalMaterial` has a higher performance cost, per pixel, than other three.js materials. Most effects are disabled by default, and add cost as they are enabled. For best results, always specify an environment map when using this material.

<a id="Constructor"></a>

## Constructor

### new MeshPhysicalMaterial( parameters : Object )

Constructs a new mesh physical material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="anisotropy"></a>

### .anisotropy : number

The anisotropy strength, from `0.0` to `1.0`.

Default is `0`.

<a id="anisotropyMap"></a>

### .anisotropyMap : Texture

Red and green channels represent the anisotropy direction in `[-1, 1]` tangent, bitangent space, to be rotated by `anisotropyRotation`. The blue channel contains strength as `[0, 1]` to be multiplied by `anisotropy`.

`anisotropyMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="anisotropyRotation"></a>

### .anisotropyRotation : number

The rotation of the anisotropy in tangent, bitangent space, measured in radians counter-clockwise from the tangent. When `anisotropyMap` is present, this property provides additional rotation to the vectors in the texture.

Default is `0`.

<a id="attenuationColor"></a>

### .attenuationColor : Color

The color that white light turns into due to absorption when reaching the attenuation distance.

Default is `(1,1,1)`.

<a id="attenuationDistance"></a>

### .attenuationDistance : number

Density of the medium given as the average distance that light travels in the medium before interacting with a particle. The value is given in world space units, and must be greater than zero.

Default is `Infinity`.

<a id="clearcoat"></a>

### .clearcoat : number

Represents the intensity of the clear coat layer, from `0.0` to `1.0`. Use clear coat related properties to enable multilayer materials that have a thin translucent layer over the base layer.

Default is `0`.

<a id="clearcoatMap"></a>

### .clearcoatMap : Texture

The red channel of this texture is multiplied against `clearcoat`, for per-pixel control over a coating's intensity.

`clearcoatMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="clearcoatNormalMap"></a>

### .clearcoatNormalMap : Texture

Can be used to enable independent normals for the clear coat layer.

`clearcoatNormalMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="clearcoatNormalScale"></a>

### .clearcoatNormalScale : Vector2

How much `clearcoatNormalMap` affects the clear coat layer, from `(0,0)` to `(1,1)`.

Default is `(1,1)`.

<a id="clearcoatRoughness"></a>

### .clearcoatRoughness : number

Roughness of the clear coat layer, from `0.0` to `1.0`.

Default is `0`.

<a id="clearcoatRoughnessMap"></a>

### .clearcoatRoughnessMap : Texture

The green channel of this texture is multiplied against `clearcoatRoughness`, for per-pixel control over a coating's roughness.

`clearcoatRoughnessMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="diffuseRoughness"></a>

### .diffuseRoughness : number

Roughness of the diffuse layer, from `0.0` to `1.0`. A value of `0.0` uses Lambertian diffuse reflection. Values above `0.0` use the EON energy-preserving rough diffuse model.

Default is `0`.

<a id="diffuseRoughnessMap"></a>

### .diffuseRoughnessMap : Texture

The red channel of this texture is multiplied against `diffuseRoughness`, for per-pixel control over the diffuse roughness.

`diffuseRoughnessMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="dispersion"></a>

### .dispersion : number

Defines the strength of the angular separation of colors (chromatic aberration) transmitting through a relatively clear volume. Any value zero or larger is valid, the typical range of realistic values is `[0, 1]`. This property can be only be used with transmissive objects.

Default is `0`.

<a id="ior"></a>

### .ior : number

Index-of-refraction for non-metallic materials, from `1.0` to `2.333`.

Default is `1.5`.

<a id="iridescence"></a>

### .iridescence : number

The intensity of the iridescence layer, simulating RGB color shift based on the angle between the surface and the viewer, from `0.0` to `1.0`.

Default is `0`.

<a id="iridescenceIOR"></a>

### .iridescenceIOR : number

Strength of the iridescence RGB color shift effect, represented by an index-of-refraction. Between `1.0` to `2.333`.

Default is `1.3`.

<a id="iridescenceMap"></a>

### .iridescenceMap : Texture

The red channel of this texture is multiplied against `iridescence`, for per-pixel control over iridescence.

`iridescenceMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="iridescenceThicknessMap"></a>

### .iridescenceThicknessMap : Texture

A texture that defines the thickness of the iridescence layer, stored in the green channel. Minimum and maximum values of thickness are defined by `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum`:

*   `0.0` in the green channel will result in thickness equal to `iridescenceThicknessMinimum`.
*   `1.0` in the green channel will result in thickness equal to `iridescenceThicknessMaximum`.
*   Values in-between will linearly interpolate between both values.

`iridescenceThicknessMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="iridescenceThicknessMaximum"></a>

### .iridescenceThicknessMaximum : number

The maximum thickness of the iridescence layer in nanometers. If no `iridescenceThicknessMap` is defined, this value is used as the thickness.

Default is `400`.

<a id="iridescenceThicknessMinimum"></a>

### .iridescenceThicknessMinimum : number

The minimum thickness of the iridescence layer in nanometers.

Default is `100`.

<a id="iridescenceThicknessRange"></a>

### .iridescenceThicknessRange : Array.<number, number>

Array of exactly 2 elements, specifying minimum and maximum thickness of the iridescence layer.

Default is `[100,400]`.

**Deprecated:** since r187. Use [MeshPhysicalMaterial#iridescenceThicknessMinimum](#iridescenceThicknessMinimum) and [MeshPhysicalMaterial#iridescenceThicknessMaximum](#iridescenceThicknessMaximum) instead.

<a id="isMeshPhysicalMaterial"></a>

### .isMeshPhysicalMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="reflectivity"></a>

### .reflectivity : number

Degree of reflectivity, from `0.0` to `1.0`. Default is `0.5`, which corresponds to an index-of-refraction of `1.5`.

This models the reflectivity of non-metallic materials. It has no effect when `metalness` is `1.0`

Default is `0.5`.

<a id="retroreflectivity"></a>

### .retroreflectivity : number

The strength of retroreflection, from `0.0` to `1.0`. A value of `1.0` evaluates the material's microfacet reflection with the view direction reflected about the surface normal, redirecting the specular lobe back toward the light source.

Default is `0`.

<a id="sheen"></a>

### .sheen : number

The intensity of the sheen layer, from `0.0` to `1.0`.

Default is `0`.

<a id="sheenColor"></a>

### .sheenColor : Color

The sheen tint.

Default is `(0,0,0)`.

<a id="sheenColorMap"></a>

### .sheenColorMap : Texture

The RGB channels of this texture are multiplied against `sheenColor`, for per-pixel control over sheen tint.

`sheenColorMap` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `sheenColorMap` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="sheenRoughness"></a>

### .sheenRoughness : number

Roughness of the sheen layer, from `0.0` to `1.0`.

Default is `1`.

<a id="sheenRoughnessMap"></a>

### .sheenRoughnessMap : Texture

The alpha channel of this texture is multiplied against `sheenRoughness`, for per-pixel control over sheen roughness.

`sheenRoughnessMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="specularColor"></a>

### .specularColor : Color

Tints the specular reflection at normal incidence for non-metals only.

Default is `(1,1,1)`.

<a id="specularColorMap"></a>

### .specularColorMap : Texture

The RGB channels of this texture are multiplied against `specularColor`, for per-pixel control over specular color.

`specularColorMap` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `specularColorMap` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="specularIntensity"></a>

### .specularIntensity : number

A float that scales the amount of specular reflection for non-metals only. When set to zero, the model is effectively Lambertian. From `0.0` to `1.0`.

Default is `1`.

<a id="specularIntensityMap"></a>

### .specularIntensityMap : Texture

The alpha channel of this texture is multiplied against `specularIntensity`, for per-pixel control over specular intensity.

`specularIntensityMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="thickness"></a>

### .thickness : number

The thickness of the volume beneath the surface. The value is given in the coordinate space of the mesh. If the value is `0` the material is thin-walled. Otherwise the material is a volume boundary.

Default is `0`.

<a id="thicknessMap"></a>

### .thicknessMap : Texture

A texture that defines the thickness, stored in the green channel. This will be multiplied by `thickness`.

`thicknessMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="transmission"></a>

### .transmission : number

Degree of transmission (or optical transparency), from `0.0` to `1.0`.

Thin, transparent or semitransparent, plastic or glass materials remain largely reflective even if they are fully transmissive. The transmission property can be used to model these materials.

When transmission is non-zero, `opacity` should be set to `1`.

Default is `0`.

<a id="transmissionMap"></a>

### .transmissionMap : Texture

The red channel of this texture is multiplied against `transmission`, for per-pixel control over optical transparency.

`transmissionMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="Source"></a>

## Source

[src/materials/MeshPhysicalMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/MeshPhysicalMaterial.js)
