> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ProgressiveLightMap.html.md) · [API online](https://threejs.org/docs/pages/ProgressiveLightMap.html)

<a id="ProgressiveLightMap"></a>

# ProgressiveLightMap

Progressive Light Map Accumulator, by [zalo](https://github.com/zalo/).

To use, simply construct a `ProgressiveLightMap` object, `plmap.addObjectsToLightMap(object)` an array of semi-static objects and lights to the class once, and then call `plmap.update(camera)` every frame to begin accumulating lighting samples.

This should begin accumulating lightmaps which apply to your objects, so you can start jittering lighting to achieve the texture-space effect you're looking for.

This class can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import from `ProgressiveLightMapGPU.js`.

<a id="Import"></a>

## Import

ProgressiveLightMap is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ProgressiveLightMap } from 'three/addons/misc/ProgressiveLightMap.js';
```

<a id="Constructor"></a>

## Constructor

### new ProgressiveLightMap( renderer : WebGLRenderer, res : number )

Constructs a new progressive light map.

**renderer**

The renderer.

**res**

The side-long dimension of the total lightmap.

Default is `1024`.

<a id="Properties"></a>

## Properties

<a id="renderer"></a>

### .renderer : WebGLRenderer

The renderer.

<a id="res"></a>

### .res : number

The side-long dimension of the total lightmap.

Default is `1024`.

<a id="Methods"></a>

## Methods

<a id="addObjectsToLightMap"></a>

### .addObjectsToLightMap( objects : Array.<Object3D> )

Sets these objects' materials' lightmaps and modifies their uv1's.

**objects**

An array of objects and lights to set up your lightmap.

### .dispose()

Frees all internal resources.

<a id="showDebugLightmap"></a>

### .showDebugLightmap( visible : boolean, position : Vector3 )

Draws the lightmap in the main scene. Call this after adding the objects to it.

**visible**

Whether the debug plane should be visible

**position**

Where the debug plane should be drawn

<a id="update"></a>

### .update( camera : Camera, blendWindow : number, blurEdges : boolean )

This function renders each mesh one at a time into their respective surface maps.

**camera**

The camera the scene is rendered with.

**blendWindow**

When >1, samples will accumulate over time.

Default is `100`.

**blurEdges**

Whether to fix UV Edges via blurring.

Default is `true`.

<a id="Source"></a>

## Source

[examples/jsm/misc/ProgressiveLightMap.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/ProgressiveLightMap.js)
