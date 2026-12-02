> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshDepthMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshDepthMaterial.html)

*Inheritance: EventDispatcher → Material →*

<a id="MeshDepthMaterial"></a>

# MeshDepthMaterial

A material for drawing geometry by depth. Depth is based off of the camera near and far plane. White is nearest, black is farthest.

<a id="Constructor"></a>

## Constructor

### new MeshDepthMaterial( parameters : Object )

Constructs a new mesh depth material.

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

<a id="depthPacking"></a>

### .depthPacking : BasicDepthPacking | RGBADepthPacking | RGBDepthPacking | RGDepthPacking

Type for depth packing.

Default is `BasicDepthPacking`.

<a id="displacementBias"></a>

### .displacementBias : number

The offset of the displacement map's values on the mesh's vertices. The bias is added to the scaled sample of the displacement map. Without a displacement map set, this value is not applied.

Default is `0`.

<a id="displacementMap"></a>

### .displacementMap : Texture

The displacement map affects the position of the mesh's vertices. Unlike other maps which only affect the light and shade of the material the displaced vertices can cast shadows, block other objects, and otherwise act as real geometry. The displacement texture is an image where the value of each pixel (white being the highest) is mapped against, and repositions, the vertices of the mesh.

`displacementMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="displacementScale"></a>

### .displacementScale : number

How much the displacement map affects the mesh (where black is no displacement, and white is maximum displacement). Without a displacement map set, this value is not applied.

Default is `1`.

<a id="isMeshDepthMaterial"></a>

### .isMeshDepthMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="map"></a>

### .map : Texture

The color map. May optionally include an alpha channel, typically combined with [Material#transparent](Material.md#transparent) or [Material#alphaTest](Material.md#alphaTest).

`map` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `map` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="wireframe"></a>

### .wireframe : boolean

Renders the geometry as a wireframe.

Default is `false`.

<a id="wireframeLinewidth"></a>

### .wireframeLinewidth : number

Controls the thickness of the wireframe.

WebGL and WebGPU ignore this property and always render 1 pixel wide lines.

Default is `1`.

<a id="Source"></a>

## Source

[src/materials/MeshDepthMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/MeshDepthMaterial.js)
