> Three.js r187 · Addons / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FlakesTexture.html.md) · [API online](https://threejs.org/docs/pages/FlakesTexture.html)

<a id="FlakesTexture"></a>

# FlakesTexture

Utility class for generating a flakes texture image. This image might be used as a normal map to produce a car paint like effect.

<a id="Import"></a>

## Import

FlakesTexture is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FlakesTexture } from 'three/addons/textures/FlakesTexture.js';
```

<a id="Constructor"></a>

## Constructor

### new FlakesTexture( width : number, height : number ) : HTMLCanvasElement

Generates a new flakes texture image. The result is a canvas that can be used as an input for [CanvasTexture](CanvasTexture.md).

**width**

The width of the image.

Default is `512`.

**height**

The height of the image.

Default is `512`.

**Returns:** The generated image.

<a id="Source"></a>

## Source

[examples/jsm/textures/FlakesTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/textures/FlakesTexture.js)
