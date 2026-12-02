> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightProbeGenerator.html.md) · [API online](https://threejs.org/docs/pages/LightProbeGenerator.html)

<a id="LightProbeGenerator"></a>

# LightProbeGenerator

Utility class for creating instances of [LightProbe](LightProbe.md).

<a id="Import"></a>

## Import

LightProbeGenerator is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LightProbeGenerator } from 'three/addons/lights/LightProbeGenerator.js';
```

## Static Methods

<a id="fromCubeRenderTarget"></a>

### .fromCubeRenderTarget( renderer : WebGPURenderer | WebGLRenderer, cubeRenderTarget : CubeRenderTarget | WebGLCubeRenderTarget ) : Promise.<LightProbe> (async)

Creates a light probe from the given (radiance) environment map. The method expects that the environment map is represented as a cube render target.

The cube render target must be in RGBA so `cubeRenderTarget.texture.format` must be set to [RGBAFormat](global.md#RGBAFormat).

**renderer**

The renderer.

**cubeRenderTarget**

The environment map.

**Returns:** A Promise that resolves with the created light probe.

<a id="fromCubeTexture"></a>

### .fromCubeTexture( cubeTexture : CubeTexture ) : LightProbe

Creates a light probe from the given (radiance) environment map. The method expects that the environment map is represented as a cube texture.

**cubeTexture**

The environment map.

**Returns:** The created light probe.

<a id="Source"></a>

## Source

[examples/jsm/lights/LightProbeGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/LightProbeGenerator.js)
