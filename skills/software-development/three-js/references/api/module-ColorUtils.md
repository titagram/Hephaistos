> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-ColorUtils.html.md) · [API online](https://threejs.org/docs/pages/module-ColorUtils.html)

<a id="ColorUtils"></a>

# ColorUtils

<a id="Import"></a>

## Import

ColorUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as ColorUtils from 'three/addons/utils/ColorUtils.js';
```

<a id="Methods"></a>

## Methods

<a id="setKelvin"></a>

### .setKelvin( color : Color, kelvin : number ) : Color (inner)

Sets the given color from a color temperature in Kelvin.

Converts a correlated color temperature (CTT) to an approximate sRGB color using Tanner Helland's algorithm. Useful for physically-based lighting setups — e.g. candle flame (~1900K), tungsten bulb (~3200K), daylight (~6500K), or clear blue sky (~10000K). Values outside \[1000, 40000\] are clamped.

Reference: https://tannerhelland.com/2012/09/18/convert-temperature-rgb-algorithm-code.html

**color**

The color to set.

**kelvin**

Color temperature in Kelvin. Clamped to \[1000, 40000\].

**Returns:** The updated color.

<a id="Source"></a>

## Source

[examples/jsm/utils/ColorUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/ColorUtils.js)
