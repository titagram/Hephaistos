> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshBasicMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshBasicMaterial.html)

*Inheritance: EventDispatcher → Material →*

<a id="MeshBasicMaterial"></a>

# MeshBasicMaterial

A material for drawing geometries in a simple shaded (flat or wireframe) way.

This material is not affected by lights.

<a id="Constructor"></a>

## Constructor

### new MeshBasicMaterial( parameters : Object )

Constructs a new mesh basic material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="alphaMap"></a>

### .alphaMap : Texture

The alpha map is a grayscale texture that controls the opacity across the surface (black: fully transparent; white: fully opaque).

Only the color of the texture is used, ignoring the alpha channel if one exists. For RGB and RGBA textures, the renderer will use the green channel when sampling this texture due to the extra bit of precision provided for green in DXT-compressed and uncompressed RGB 565 formats. Luminance-only and luminance/alpha textures will also still work as expected.

`alphaMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="aoMap"></a>

### .aoMap : Texture

The red channel of this texture is used as the ambient occlusion map. Requires a second set of UVs.

`aoMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="aoMapIntensity"></a>

### .aoMapIntensity : number

Intensity of the ambient occlusion effect. Range is `[0,1]`, where `0` disables ambient occlusion. Where intensity is `1` and the AO map's red channel is also `1`, ambient light is fully occluded on a surface.

Default is `1`.

<a id="color"></a>

### .color : Color

Color of the material.

Default is `(1,1,1)`.

<a id="combine"></a>

### .combine : MultiplyOperation | MixOperation | AddOperation

How to combine the result of the surface's color with the environment map, if any.

When set to `MixOperation`, the [MeshBasicMaterial#reflectivity](#reflectivity) is used to blend between the two colors.

Default is `MultiplyOperation`.

<a id="envMap"></a>

### .envMap : Texture

The environment map.

`envMap` represents luminance data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `envMap` textures set `texture.colorSpace = LinearSRGBColorSpace` and use float-type formats such as `.exr` or `.hdr`.

Default is `null`.

<a id="envMapRotation"></a>

### .envMapRotation : Euler

The rotation of the environment map in radians.

Default is `(0,0,0)`.

<a id="fog"></a>

### .fog : boolean

Whether the material is affected by fog or not.

Default is `true`.

<a id="isMeshBasicMaterial"></a>

### .isMeshBasicMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lightMap"></a>

### .lightMap : Texture

The light map. Requires a second set of UVs.

`lightMap` represents pre-baked illuminance data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `lightMap` textures set `texture.colorSpace = LinearSRGBColorSpace` and use float-type formats such as `.exr` or `.hdr`.

Default is `null`.

<a id="lightMapIntensity"></a>

### .lightMapIntensity : number

Intensity of the baked light.

Default is `1`.

<a id="map"></a>

### .map : Texture

The color map. May optionally include an alpha channel, typically combined with [Material#transparent](Material.md#transparent) or [Material#alphaTest](Material.md#alphaTest). The texture map color is modulated by the diffuse `color`.

`map` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `map` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="reflectivity"></a>

### .reflectivity : number

How much the environment map affects the surface. The valid range is between `0` (no reflections) and `1` (full reflections).

Default is `1`.

<a id="refractionRatio"></a>

### .refractionRatio : number

The index of refraction (IOR) of air (approximately 1) divided by the index of refraction of the material. It is used with environment mapping modes [CubeRefractionMapping](global.md#CubeRefractionMapping) and [EquirectangularRefractionMapping](global.md#EquirectangularRefractionMapping). The refraction ratio should not exceed `1`.

Default is `0.98`.

<a id="specularMap"></a>

### .specularMap : Texture

Specular map used by the material.

`specularMap` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `specularMap` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="wireframe"></a>

### .wireframe : boolean

Renders the geometry as a wireframe.

Default is `false`.

<a id="wireframeLinecap"></a>

### .wireframeLinecap : 'round' | 'bevel' | 'miter'

Defines appearance of wireframe ends.

Can only be used with [SVGRenderer](SVGRenderer.md).

Default is `'round'`.

<a id="wireframeLinejoin"></a>

### .wireframeLinejoin : 'round' | 'bevel' | 'miter'

Defines appearance of wireframe joints.

Can only be used with [SVGRenderer](SVGRenderer.md).

Default is `'round'`.

<a id="wireframeLinewidth"></a>

### .wireframeLinewidth : number

Controls the thickness of the wireframe.

Can only be used with [SVGRenderer](SVGRenderer.md).

Default is `1`.

<a id="Source"></a>

## Source

[src/materials/MeshBasicMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/MeshBasicMaterial.js)
