> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-WebGLTextureUtils.html.md) · [API online](https://threejs.org/docs/pages/module-WebGLTextureUtils.html)

<a id="WebGLTextureUtils"></a>

# WebGLTextureUtils

<a id="Import"></a>

## Import

WebGLTextureUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as WebGLTextureUtils from 'three/addons/utils/WebGLTextureUtils.js';
```

## Static Methods

<a id="decompress"></a>

### .decompress( texture : CompressedTexture, maxTextureSize : number, renderer : WebGLRenderer ) : CanvasTexture

Returns an uncompressed version of the given compressed texture.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the function from [module:WebGPUTextureUtils](module-WebGPUTextureUtils.md).

**texture**

The compressed texture.

**maxTextureSize**

The maximum size of the uncompressed texture.

Default is `Infinity`.

**renderer**

A reference to a renderer.

Default is `null`.

**Returns:** The uncompressed texture.

<a id="Source"></a>

## Source

[examples/jsm/utils/WebGLTextureUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/WebGLTextureUtils.js)
