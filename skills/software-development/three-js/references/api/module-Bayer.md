> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-Bayer.html.md) · [API online](https://threejs.org/docs/pages/module-Bayer.html)

<a id="Bayer"></a>

# Bayer

<a id="Import"></a>

## Import

Bayer is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { bayer16 } from 'three/addons/tsl/math/Bayer.js';
```

## Static Methods

<a id="bayer16"></a>

### .bayer16( uv : Node.<vec2> ) : Node.<vec4>

This TSL function can be used to sample a Bayer16 texture which is a 16x16 texture with a Bayer Matrix pattern. It can be used for dithering effects but also as an alternative to blue-noise. When used with Ray Marching specifically in [VolumeNodeMaterial#offsetNode](VolumeNodeMaterial.md#offsetNode), it reduces banding problem, thus being able to use fewer steps without affecting the visuals as much.

**uv**

The uv to sample the bayer16 texture.

**Returns:** The sampled bayer value.

<a id="bayerDither"></a>

### .bayerDither( color : Node.<vec3>, steps : Node.<float> ) : Node.<vec3>

This TSL function applies Bayer dithering to a color input. It uses a 4x4 Bayer matrix pattern to add structured noise before color quantization, which helps reduce visible color banding when limiting color depth.

**color**

The input color to apply dithering to.

**steps**

The number of color steps per channel.

Default is `32`.

**Returns:** The dithered color ready for quantization.

<a id="Source"></a>

## Source

[examples/jsm/tsl/math/Bayer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/math/Bayer.js)
