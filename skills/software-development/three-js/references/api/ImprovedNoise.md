> Three.js r187 · Addons / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ImprovedNoise.html.md) · [API online](https://threejs.org/docs/pages/ImprovedNoise.html)

<a id="ImprovedNoise"></a>

# ImprovedNoise

A utility class providing a 3D noise function.

The code is based on [IMPROVED NOISE](https://cs.nyu.edu/~perlin/noise/) by Ken Perlin, 2002.

<a id="Import"></a>

## Import

ImprovedNoise is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ImprovedNoise } from 'three/addons/math/ImprovedNoise.js';
```

<a id="Constructor"></a>

## Constructor

### new ImprovedNoise()

<a id="Methods"></a>

## Methods

<a id="noise"></a>

### .noise( x : number, y : number, z : number ) : number

Returns a noise value for the given parameters.

**x**

The x coordinate.

**y**

The y coordinate.

**z**

The z coordinate.

**Returns:** The noise value.

<a id="Source"></a>

## Source

[examples/jsm/math/ImprovedNoise.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/math/ImprovedNoise.js)
