> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-SSAOShader.html.md) · [API online](https://threejs.org/docs/pages/module-SSAOShader.html)

<a id="SSAOShader"></a>

# SSAOShader

<a id="Import"></a>

## Import

SSAOShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SSAOShader } from 'three/addons/shaders/SSAOShader.js';
```

<a id="Properties"></a>

## Properties

<a id="SSAOBlurShader"></a>

### .SSAOBlurShader : Object (inner, constant)

SSAO blur shader.

<a id="SSAODepthShader"></a>

### .SSAODepthShader : ShaderMaterial~Shader (inner, constant)

SSAO depth shader.

### .SSAOShader : ShaderMaterial~Shader (inner, constant)

SSAO shader.

References:

*   [http://john-chapman-graphics.blogspot.com/2013/01/ssao-tutorial.html](http://john-chapman-graphics.blogspot.com/2013/01/ssao-tutorial.html)
*   [https://learnopengl.com/Advanced-Lighting/SSAO](https://learnopengl.com/Advanced-Lighting/SSAO)
*   [https://github.com/McNopper/OpenGL/blob/master/Example28/shader/ssao.frag.glsl](https://github.com/McNopper/OpenGL/blob/master/Example28/shader/ssao.frag.glsl)

<a id="Source"></a>

## Source

[examples/jsm/shaders/SSAOShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/SSAOShader.js)
