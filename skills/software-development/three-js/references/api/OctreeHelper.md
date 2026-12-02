> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OctreeHelper.html.md) · [API online](https://threejs.org/docs/pages/OctreeHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="OctreeHelper"></a>

# OctreeHelper

A helper for visualizing an Octree.

## Code Example

```js
const helper = new OctreeHelper( octree );
scene.add( helper );
```

<a id="Import"></a>

## Import

OctreeHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OctreeHelper } from 'three/addons/helpers/OctreeHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new OctreeHelper( octree : Octree, color : number | Color | string )

Constructs a new Octree helper.

**octree**

The octree to visualize.

**color**

The helper's color.

Default is `0xffff00`.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : number | Color | string

The helper's color.

<a id="octree"></a>

### .octree : Octree

The octree to visualize.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

### .update()

Updates the helper. This method must be called whenever the Octree's structure is changed.

<a id="Source"></a>

## Source

[examples/jsm/helpers/OctreeHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/OctreeHelper.js)
