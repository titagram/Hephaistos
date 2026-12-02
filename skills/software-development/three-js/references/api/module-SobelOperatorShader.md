> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-SobelOperatorShader.html.md) · [API online](https://threejs.org/docs/pages/module-SobelOperatorShader.html)

<a id="SobelOperatorShader"></a>

# SobelOperatorShader

<a id="Import"></a>

## Import

SobelOperatorShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SobelOperatorShader } from 'three/addons/shaders/SobelOperatorShader.js';
```

<a id="Properties"></a>

## Properties

### .SobelOperatorShader : ShaderMaterial~Shader (inner, constant)

Sobel Edge Detection (see [https://youtu.be/uihBwtPIBxM](https://youtu.be/uihBwtPIBxM)).

As mentioned in the video the Sobel operator expects a grayscale image as input.

<a id="Source"></a>

## Source

[examples/jsm/shaders/SobelOperatorShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/SobelOperatorShader.js)
