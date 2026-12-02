> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-WebGPUTextureUtils.html.md) · [API online](https://threejs.org/docs/pages/module-WebGPUTextureUtils.html)

<a id="WebGPUTextureUtils"></a>

# WebGPUTextureUtils

<a id="Import"></a>

## Import

WebGPUTextureUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as WebGPUTextureUtils from 'three/addons/utils/WebGPUTextureUtils.js';
```

## Static Methods

<a id="decompress"></a>

### .decompress( blitTexture : CompressedTexture, maxTextureSize : number, renderer : WebGPURenderer ) : Promise.<CanvasTexture> (async)

Returns an uncompressed version of the given compressed texture.

This module can only be used with [WebGPURenderer](WebGPURenderer.md). When using [WebGLRenderer](WebGLRenderer.md), import the function from [module:WebGLTextureUtils](module-WebGLTextureUtils.md).

**blitTexture**

The compressed texture.

**maxTextureSize**

The maximum size of the uncompressed texture.

Default is `Infinity`.

**renderer**

A reference to a renderer.

Default is `null`.

**Returns:** A Promise that resolved with the uncompressed texture.

<a id="Source"></a>

## Source

[examples/jsm/utils/WebGPUTextureUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/WebGPUTextureUtils.js)
