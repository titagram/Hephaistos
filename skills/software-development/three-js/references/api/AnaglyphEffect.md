> Three.js r187 · Addons / Effects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnaglyphEffect.html.md) · [API online](https://threejs.org/docs/pages/AnaglyphEffect.html)

<a id="AnaglyphEffect"></a>

# AnaglyphEffect

A class that creates an anaglyph effect using physically-correct off-axis stereo projection.

This implementation uses CameraUtils.frameCorners() to align stereo camera frustums to a virtual screen plane, providing accurate depth perception with zero parallax at the plane distance.

Note that this class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [AnaglyphPassNode](AnaglyphPassNode.md).

<a id="Import"></a>

## Import

AnaglyphEffect is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { AnaglyphEffect } from 'three/addons/effects/AnaglyphEffect.js';
```

<a id="Constructor"></a>

## Constructor

### new AnaglyphEffect( renderer : WebGLRenderer, width : number, height : number )

Constructs a new anaglyph effect.

**renderer**

The renderer.

**width**

The width of the effect in physical pixels.

Default is `512`.

**height**

The height of the effect in physical pixels.

Default is `512`.

<a id="Properties"></a>

## Properties

<a id="eyeSep"></a>

### .eyeSep : number

The interpupillary distance (eye separation) in world units. Typical human IPD is 0.064 meters (64mm).

Default is `0.064`.

<a id="planeDistance"></a>

### .planeDistance : number

The distance in world units from the viewer to the virtual screen plane where zero parallax (screen depth) occurs. Objects at this distance appear at the screen surface. Objects closer appear in front of the screen (negative parallax). Objects further appear behind the screen (positive parallax).

The screen dimensions are derived from the camera's FOV and aspect ratio at this distance, ensuring the stereo view matches the camera's field of view.

Default is `0.5`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the effect is no longer required.

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

When using this effect, this method should be called instead of the default [WebGLRenderer#render](WebGLRenderer.md#render).

**scene**

The scene to render.

**camera**

The camera.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Resizes the effect.

**width**

The width of the effect in logical pixels.

**height**

The height of the effect in logical pixels.

<a id="Source"></a>

## Source

[examples/jsm/effects/AnaglyphEffect.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/effects/AnaglyphEffect.js)
