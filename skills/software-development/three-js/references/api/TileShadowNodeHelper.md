> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TileShadowNodeHelper.html.md) · [API online](https://threejs.org/docs/pages/TileShadowNodeHelper.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="TileShadowNodeHelper"></a>

# TileShadowNodeHelper

Helper class to manage and display debug visuals for TileShadowNode.

<a id="Import"></a>

## Import

TileShadowNodeHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TileShadowNodeHelper } from 'three/addons/tsl/shadows/TileShadowNodeHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new TileShadowNodeHelper( tileShadowNode : TileShadowNode )

**tileShadowNode**

The TileShadowNode instance to debug.

<a id="Methods"></a>

## Methods

### .dispose()

Removes all debug objects (planes and helpers) from the scene.

**Overrides:** [Group#dispose](https://threejs.org/docs/pages/Group.html#dispose)

### .init()

Initializes the debug displays (planes and camera helpers). Should be called after TileShadowNode has initialized its lights and shadow nodes.

### .update()

Updates the debug visuals (specifically camera helpers). Should be called within TileShadowNode's update method.

<a id="Source"></a>

## Source

[examples/jsm/tsl/shadows/TileShadowNodeHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/shadows/TileShadowNodeHelper.js)
