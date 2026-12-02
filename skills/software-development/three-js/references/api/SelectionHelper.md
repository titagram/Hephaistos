> Three.js r187 · Addons / Interactive · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SelectionHelper.html.md) · [API online](https://threejs.org/docs/pages/SelectionHelper.html)

<a id="SelectionHelper"></a>

# SelectionHelper

A helper for [SelectionBox](SelectionBox.md).

It visualizes the current selection box with a `div` container element.

<a id="Import"></a>

## Import

SelectionHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SelectionHelper } from 'three/addons/interactive/SelectionHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new SelectionHelper( renderer : WebGPURenderer | WebGLRenderer, cssClassName : string )

Constructs a new selection helper.

**renderer**

The renderer.

**cssClassName**

The CSS class name of the `div`.

<a id="Properties"></a>

## Properties

<a id="element"></a>

### .element : HTMLDivElement

The visualization of the selection box.

<a id="enabled"></a>

### .enabled : boolean

Whether helper is enabled or not.

Default is `true`.

<a id="isDown"></a>

### .isDown : boolean

Whether the mouse or pointer is pressed down.

Default is `false`.

<a id="renderer"></a>

### .renderer : WebGPURenderer | WebGLRenderer

A reference to the renderer.

<a id="Methods"></a>

## Methods

### .dispose()

Call this method if you no longer want use to the controls. It frees all internal resources and removes all event listeners.

<a id="Source"></a>

## Source

[examples/jsm/interactive/SelectionHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/interactive/SelectionHelper.js)
