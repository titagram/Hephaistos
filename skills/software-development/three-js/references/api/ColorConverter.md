> Three.js r187 · Addons / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ColorConverter.html.md) · [API online](https://threejs.org/docs/pages/ColorConverter.html)

<a id="ColorConverter"></a>

# ColorConverter

A utility class with helper functions for color conversion.

<a id="Import"></a>

## Import

ColorConverter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ColorConverter } from 'three/addons/math/ColorConverter.js';
```

## Static Methods

<a id="getHSV"></a>

### .getHSV( color : Color, target : Object ) : Object

Returns a HSV color representation of the given color object.

**color**

The color to get HSV values from.

**target**

The target object that is used to store the method's result.

**Returns:** The HSV color.

<a id="setHSV"></a>

### .setHSV( color : Color, h : number, s : number, v : number ) : Color

Sets the given HSV color definition to the given color object.

**color**

The color to set.

**h**

The hue.

**s**

The saturation.

**v**

The value.

**Returns:** The update color.

<a id="Source"></a>

## Source

[examples/jsm/math/ColorConverter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/math/ColorConverter.js)
