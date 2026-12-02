> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshNormalMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshNormalMaterial.html)

*Inheritance: EventDispatcher → Material →*

<a id="MeshNormalMaterial"></a>

# MeshNormalMaterial

A material that maps the normal vectors to RGB colors.

<a id="Constructor"></a>

## Constructor

### new MeshNormalMaterial( parameters : Object )

Constructs a new mesh normal material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="bumpMap"></a>

### .bumpMap : Texture

The texture to create a bump map. The black and white values map to the perceived depth in relation to the lights. Bump doesn't actually affect the geometry of the object, only the lighting. If a normal map is defined this will be ignored.

`bumpMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="bumpScale"></a>

### .bumpScale : number

How much the bump map affects the material. Typical range is `[0,1]`.

Default is `1`.

<a id="displacementBias"></a>

### .displacementBias : number

The offset of the displacement map's values on the mesh's vertices. The bias is added to the scaled sample of the displacement map. Without a displacement map set, this value is not applied.

Default is `0`.

<a id="displacementMap"></a>

### .displacementMap : Texture

The displacement map affects the position of the mesh's vertices. Unlike other maps which only affect the light and shade of the material the displaced vertices can cast shadows, block other objects, and otherwise act as real geometry. The displacement texture is an image where the value of each pixel (white being the highest) is mapped against, and repositions, the vertices of the mesh. For best results, pair a displacement map with a matching normal map, since the renderer can not recompute surface normals from the displaced vertices.

Default is `null`.

<a id="displacementScale"></a>

### .displacementScale : number

How much the displacement map affects the mesh (where black is no displacement, and white is maximum displacement). Without a displacement map set, this value is not applied.

Default is `1`.

<a id="flatShading"></a>

### .flatShading : boolean

Whether the material is rendered with flat shading or not.

Default is `false`.

<a id="isMeshNormalMaterial"></a>

### .isMeshNormalMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="normalMap"></a>

### .normalMap : Texture

The texture to create a normal map. The RGB values affect the surface normal for each pixel fragment and change the way the color is lit. Normal maps do not change the actual shape of the surface, only the lighting. In case the material has a normal map authored using the left handed convention, the `y` component of `normalScale` should be negated to compensate for the different handedness.

`normalMap` represents non-color data. Any texture assigned must have `texture.colorSpace = NoColorSpace` (default).

Default is `null`.

<a id="normalMapType"></a>

### .normalMapType : TangentSpaceNormalMap | ObjectSpaceNormalMap

The type of normal map.

Default is `TangentSpaceNormalMap`.

<a id="normalScale"></a>

### .normalScale : Vector2

How much the normal map affects the material. Typical value range is `[0,1]`.

Default is `(1,1)`.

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

[src/materials/MeshNormalMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/MeshNormalMaterial.js)
