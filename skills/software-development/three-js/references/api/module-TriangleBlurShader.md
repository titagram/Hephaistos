> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-TriangleBlurShader.html.md) · [API online](https://threejs.org/docs/pages/module-TriangleBlurShader.html)

<a id="TriangleBlurShader"></a>

# TriangleBlurShader

<a id="Import"></a>

## Import

TriangleBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TriangleBlurShader } from 'three/addons/shaders/TriangleBlurShader.js';
```

<a id="Properties"></a>

## Properties

<a id="TechnicolorShader"></a>

### .TechnicolorShader : ShaderMaterial~Shader (inner, constant)

Simulates the look of the two-strip technicolor process popular in early 20th century films. More historical info here: [http://www.widescreenmuseum.com/oldcolor/technicolor1.htm](http://www.widescreenmuseum.com/oldcolor/technicolor1.htm) Demo here: [http://charliehoey.com/technicolor\_shader/shader\_test.html](http://charliehoey.com/technicolor_shader/shader_test.html)

<a id="ToonShader1"></a>

### .ToonShader1 : ShaderMaterial~Shader (inner, constant)

Toon1 shader.

<a id="ToonShader2"></a>

### .ToonShader2 : Object (inner, constant)

Toon2 shader.

<a id="ToonShaderDotted"></a>

### .ToonShaderDotted : Object (inner, constant)

Toon Dotted shader.

<a id="ToonShaderHatching"></a>

### .ToonShaderHatching : Object (inner, constant)

Toon Hatching shader.

### .TriangleBlurShader : ShaderMaterial~Shader (inner, constant)

Triangle blur shader based on [glfx.js triangle blur shader](https://github.com/evanw/glfx.js).

A basic blur filter, which convolves the image with a pyramid filter. The pyramid filter is separable and is applied as two perpendicular triangle filters.

<a id="Source"></a>

## Source

[examples/jsm/shaders/TechnicolorShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/TechnicolorShader.js)

## Import

TriangleBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as ToonShader from 'three/addons/shaders/ToonShader.js';
```

Collection of toon shaders.

## Properties

### .TechnicolorShader : ShaderMaterial~Shader (inner, constant)

Simulates the look of the two-strip technicolor process popular in early 20th century films. More historical info here: [http://www.widescreenmuseum.com/oldcolor/technicolor1.htm](http://www.widescreenmuseum.com/oldcolor/technicolor1.htm) Demo here: [http://charliehoey.com/technicolor\_shader/shader\_test.html](http://charliehoey.com/technicolor_shader/shader_test.html)

### .ToonShader1 : ShaderMaterial~Shader (inner, constant)

Toon1 shader.

### .ToonShader2 : Object (inner, constant)

Toon2 shader.

### .ToonShaderDotted : Object (inner, constant)

Toon Dotted shader.

### .ToonShaderHatching : Object (inner, constant)

Toon Hatching shader.

### .TriangleBlurShader : ShaderMaterial~Shader (inner, constant)

Triangle blur shader based on [glfx.js triangle blur shader](https://github.com/evanw/glfx.js).

A basic blur filter, which convolves the image with a pyramid filter. The pyramid filter is separable and is applied as two perpendicular triangle filters.

## Source

[examples/jsm/shaders/ToonShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/ToonShader.js)

## Import

TriangleBlurShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TriangleBlurShader } from 'three/addons/shaders/TriangleBlurShader.js';
```

## Properties

### .TechnicolorShader : ShaderMaterial~Shader (inner, constant)

Simulates the look of the two-strip technicolor process popular in early 20th century films. More historical info here: [http://www.widescreenmuseum.com/oldcolor/technicolor1.htm](http://www.widescreenmuseum.com/oldcolor/technicolor1.htm) Demo here: [http://charliehoey.com/technicolor\_shader/shader\_test.html](http://charliehoey.com/technicolor_shader/shader_test.html)

### .ToonShader1 : ShaderMaterial~Shader (inner, constant)

Toon1 shader.

### .ToonShader2 : Object (inner, constant)

Toon2 shader.

### .ToonShaderDotted : Object (inner, constant)

Toon Dotted shader.

### .ToonShaderHatching : Object (inner, constant)

Toon Hatching shader.

### .TriangleBlurShader : ShaderMaterial~Shader (inner, constant)

Triangle blur shader based on [glfx.js triangle blur shader](https://github.com/evanw/glfx.js).

A basic blur filter, which convolves the image with a pyramid filter. The pyramid filter is separable and is applied as two perpendicular triangle filters.

## Source

[examples/jsm/shaders/TriangleBlurShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/TriangleBlurShader.js)
