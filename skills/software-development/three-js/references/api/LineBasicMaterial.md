> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineBasicMaterial.html.md) · [API online](https://threejs.org/docs/pages/LineBasicMaterial.html)

*Inheritance: EventDispatcher → Material →*

<a id="LineBasicMaterial"></a>

# LineBasicMaterial

A material for rendering line primitives.

Materials define the appearance of renderable 3D objects.

## Code Example

```js
const material = new THREE.LineBasicMaterial( { color: 0xffffff } );
```

<a id="Constructor"></a>

## Constructor

### new LineBasicMaterial( parameters : Object )

Constructs a new line basic material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

Color of the material.

Default is `(1,1,1)`.

<a id="fog"></a>

### .fog : boolean

Whether the material is affected by fog or not.

Default is `true`.

<a id="isLineBasicMaterial"></a>

### .isLineBasicMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="linecap"></a>

### .linecap : 'butt' | 'round' | 'square'

Defines appearance of line ends.

Can only be used with [SVGRenderer](SVGRenderer.md).

Default is `'round'`.

<a id="linejoin"></a>

### .linejoin : 'round' | 'bevel' | 'miter'

Defines appearance of line joints.

Can only be used with [SVGRenderer](SVGRenderer.md).

Default is `'round'`.

<a id="linewidth"></a>

### .linewidth : number

Controls line thickness or lines.

Can only be used with [SVGRenderer](SVGRenderer.md). WebGL and WebGPU ignore this setting and always render line primitives with a width of one pixel.

Default is `1`.

<a id="map"></a>

### .map : Texture

Sets the color of the lines using data from a texture. The texture map color is modulated by the diffuse `color`.

`map` represents color data, and the texture must be assigned a [Texture#colorSpace](Texture.md#colorSpace). Most `map` textures set `texture.colorSpace = SRGBColorSpace`.

Default is `null`.

<a id="Source"></a>

## Source

[src/materials/LineBasicMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/LineBasicMaterial.js)
