> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Font.html.md) · [API online](https://threejs.org/docs/pages/Font.html)

<a id="Font"></a>

# Font

Class representing a font.

<a id="Constructor"></a>

## Constructor

### new Font( data : Object )

Constructs a new font.

**data**

The font data as JSON.

<a id="Properties"></a>

## Properties

<a id="data"></a>

### .data : Object

The font data as JSON.

<a id="isFont"></a>

### .isFont : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="generateShapes"></a>

### .generateShapes( text : string, size : number, direction : string ) : Array.<Shape>

Generates geometry shapes from the given text and size. The result of this method should be used with [ShapeGeometry](ShapeGeometry.md) to generate the actual geometry data.

**text**

The text.

**size**

The text size.

Default is `100`.

**direction**

Char direction: ltr(left to right), rtl(right to left) & tb(top bottom).

Default is `'ltr'`.

**Returns:** An array of shapes representing the text.

<a id="Source"></a>

## Source

[examples/jsm/loaders/FontLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/FontLoader.js)
