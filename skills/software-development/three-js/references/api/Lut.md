> Three.js r187 · Addons / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Lut.html.md) · [API online](https://threejs.org/docs/pages/Lut.html)

<a id="Lut"></a>

# Lut

Represents a lookup table for colormaps. It is used to determine the color values from a range of data values.

## Code Example

```js
const lut = new Lut( 'rainbow', 512 );
const color = lut.getColor( 0.5 );
```

<a id="Import"></a>

## Import

Lut is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Lut } from 'three/addons/math/Lut.js';
```

<a id="Constructor"></a>

## Constructor

### new Lut( colormap : 'rainbow' | 'cooltowarm' | 'blackbody' | 'grayscale', count : number )

Constructs a new Lut.

**colormap**

Sets a colormap from predefined list of colormaps.

Default is `'rainbow'`.

**count**

Sets the number of colors used to represent the data array.

Default is `32`.

<a id="Properties"></a>

## Properties

<a id="isLut"></a>

### .isLut : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

### .lut : Array.<Color>

The lookup table for the selected color map

<a id="map"></a>

### .map : Array.<Array.<number>>

The currently selected color map.

<a id="maxV"></a>

### .maxV : number

The maximum value to be represented with the lookup table.

Default is `1`.

<a id="minV"></a>

### .minV : number

The minimum value to be represented with the lookup table.

Default is `0`.

<a id="n"></a>

### .n : number

The number of colors of the current selected color map.

Default is `32`.

<a id="Methods"></a>

## Methods

<a id="addColorMap"></a>

### .addColorMap( name : string, arrayOfColors : Array.<Array.<number>> ) : Lut

Adds a color map to this Lut instance.

**name**

The name of the color map.

**arrayOfColors**

An array of color values. Each value is an array holding a threshold and the actual color value as a hexadecimal number.

**Returns:** A reference to this LUT.

<a id="copy"></a>

### .copy( lut : Lut ) : Lut

Copies the given lut.

**lut**

The LUT to copy.

**Returns:** A reference to this LUT.

<a id="createCanvas"></a>

### .createCanvas() : HTMLCanvasElement

Creates a canvas in order to visualize the lookup table as a texture.

**Returns:** The created canvas.

<a id="getColor"></a>

### .getColor( alpha : number ) : Color

Returns an instance of Color for the given data value.

**alpha**

The value to lookup.

**Returns:** The color from the LUT.

<a id="set"></a>

### .set( value : Lut ) : Lut

Sets the given LUT.

**value**

The LUT to set.

**Returns:** A reference to this LUT.

<a id="setColorMap"></a>

### .setColorMap( colormap : string, count : number ) : Lut

Configure the lookup table for the given color map and number of colors.

**colormap**

The name of the color map.

**count**

The number of colors.

Default is `32`.

**Returns:** A reference to this LUT.

<a id="setMax"></a>

### .setMax( max : number ) : Lut

Sets the maximum value to be represented with this LUT.

**max**

The maximum value to be represented with the lookup table.

**Returns:** A reference to this LUT.

<a id="setMin"></a>

### .setMin( min : number ) : Lut

Sets the minimum value to be represented with this LUT.

**min**

The minimum value to be represented with the lookup table.

**Returns:** A reference to this LUT.

<a id="updateCanvas"></a>

### .updateCanvas( canvas : HTMLCanvasElement ) : HTMLCanvasElement

Updates the given canvas with the Lut's data.

**canvas**

The canvas to update.

**Returns:** The updated canvas.

<a id="Source"></a>

## Source

[examples/jsm/math/Lut.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/math/Lut.js)
