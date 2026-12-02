> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LUTPass.html.md) · [API online](https://threejs.org/docs/pages/LUTPass.html)

*Inheritance: Pass → ShaderPass →*

<a id="LUTPass"></a>

# LUTPass

Pass for color grading via lookup tables.

## Code Example

```js
const lutPass = new LUTPass( { lut: lut.texture3D } );
composer.addPass( lutPass );
```

<a id="Import"></a>

## Import

LUTPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LUTPass } from 'three/addons/postprocessing/LUTPass.js';
```

<a id="Constructor"></a>

## Constructor

### new LUTPass( options : Object )

Constructs a LUT pass.

**options**

The pass options.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="intensity"></a>

### .intensity : number

The intensity.

Default is `1`.

<a id="lut"></a>

### .lut : Data3DTexture

The LUT as a 3D texture.

Default is `null`.

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/LUTPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/LUTPass.js)
