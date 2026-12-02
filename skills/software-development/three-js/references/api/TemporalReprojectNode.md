> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TemporalReprojectNode.html.md) · [API online](https://threejs.org/docs/pages/TemporalReprojectNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="TemporalReprojectNode"></a>

# TemporalReprojectNode

Temporal reprojection pass for denoising screen-space effects (SSGI, SSR, etc.).

Both modes share geometrically-weighted 4-tap bilinear history sampling and YCoCg variance clipping. Surface velocity reprojection is always sampled first. Specular mode then blends in hit-point parallax history on top of that surface result. Diffuse mode applies velocity-field divergence to detect surface stretching.

Unlike jitter-based TAA/TAAU, this node does not apply camera sub-pixel jitter — it only reprojects and accumulates history using motion vectors.

References:

*   [https://alextardif.com/TAA.html](https://alextardif.com/TAA.html)
*   [https://www.elopezr.com/temporal-aa-and-the-quest-for-the-holy-trail/](https://www.elopezr.com/temporal-aa-and-the-quest-for-the-holy-trail/)

<a id="Import"></a>

## Import

TemporalReprojectNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { temporalReproject } from 'three/addons/tsl/display/TemporalReprojectNode.js';
```

<a id="Constructor"></a>

## Constructor

### new TemporalReprojectNode( beautyNode : TextureNode, depthNode : TextureNode, normalNode : TextureNode, velocityNode : TextureNode, camera : Camera, options : TemporalReprojectNodeOptions )

**beautyNode**

**depthNode**

**normalNode**

**velocityNode**

**camera**

**options**

<a id="Properties"></a>

## Properties

<a id="accumulate"></a>

### .accumulate : boolean

When `true`, resolve output is copied into the internal history buffer each frame. When `false`, history is supplied externally via [TemporalReprojectNode#setHistoryTexture](#setHistoryTexture).

<a id="mode"></a>

### .mode : TemporalReprojectMode

<a id="Methods"></a>

## Methods

<a id="setHistoryTexture"></a>

### .setHistoryTexture( source : Object | Texture )

Supplies an external history source (e.g. a [RecurrentDenoiseNode](RecurrentDenoiseNode.md) or its texture). Only used when [TemporalReprojectNode#accumulate](#accumulate) is `false`.

**source**

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/TemporalReprojectNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/TemporalReprojectNode.js)
