> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RapierHelper.html.md) · [API online](https://threejs.org/docs/pages/RapierHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="RapierHelper"></a>

# RapierHelper

This class displays all Rapier Colliders in outline.

<a id="Import"></a>

## Import

RapierHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RapierHelper } from 'three/addons/helpers/RapierHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new RapierHelper( world : RAPIER.world )

Constructs a new Rapier debug helper.

**world**

The Rapier world to visualize.

<a id="Properties"></a>

## Properties

<a id="world"></a>

### .world : RAPIER.world

The Rapier world to visualize.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

### .update()

Call this in the render loop to update the outlines.

<a id="Source"></a>

## Source

[examples/jsm/helpers/RapierHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/RapierHelper.js)
