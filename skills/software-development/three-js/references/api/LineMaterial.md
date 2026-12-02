> Three.js r187 · Addons / Lines · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineMaterial.html.md) · [API online](https://threejs.org/docs/pages/LineMaterial.html)

*Inheritance: EventDispatcher → Material → ShaderMaterial →*

<a id="LineMaterial"></a>

# LineMaterial

A material for drawing wireframe-style geometries.

Unlike [LineBasicMaterial](LineBasicMaterial.md), it supports arbitrary line widths and allows using world units instead of screen space units. This material is used with [LineSegments2](LineSegments2.md) and [Line2](Line2.md).

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), use [Line2NodeMaterial](Line2NodeMaterial.md).

<a id="Import"></a>

## Import

LineMaterial is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LineMaterial } from 'three/addons/lines/LineMaterial.js';
```

<a id="Constructor"></a>

## Constructor

### new LineMaterial( parameters : Object )

Constructs a new line segments geometry.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="alphaToCoverage"></a>

### .alphaToCoverage : boolean

Whether to use alphaToCoverage or not. When enabled, this can improve the anti-aliasing of line edges when using MSAA.

**Overrides:** [ShaderMaterial#alphaToCoverage](https://threejs.org/docs/pages/ShaderMaterial.html#alphaToCoverage)

<a id="color"></a>

### .color : Color

The material's color.

Default is `(1,1,1)`.

<a id="dashOffset"></a>

### .dashOffset : number

Where in the dash cycle the dash starts.

Default is `0`.

<a id="dashScale"></a>

### .dashScale : number

The scale of the dashes and gaps.

Default is `1`.

<a id="dashSize"></a>

### .dashSize : number

The size of the dash.

Default is `1`.

<a id="dashed"></a>

### .dashed : boolean

Whether the line is dashed, or solid.

Default is `false`.

<a id="gapSize"></a>

### .gapSize : number

The size of the gap.

Default is `0`.

<a id="isLineMaterial"></a>

### .isLineMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="linewidth"></a>

### .linewidth : number

Controls line thickness in CSS pixel units when `worldUnits` is `false` (default), or in world units when `worldUnits` is `true`.

Default is `1`.

**Overrides:** [ShaderMaterial#linewidth](ShaderMaterial.md#linewidth)

<a id="opacity"></a>

### .opacity : number

The opacity.

Default is `1`.

**Overrides:** [ShaderMaterial#opacity](https://threejs.org/docs/pages/ShaderMaterial.html#opacity)

<a id="resolution"></a>

### .resolution : Vector2

The size of the viewport, in screen pixels. This must be kept updated to make screen-space rendering accurate. The `LineSegments2.onBeforeRender` callback performs the update for visible objects.

<a id="worldUnits"></a>

### .worldUnits : boolean

Whether the material's sizes (width, dash gaps) are in world units.

Default is `false`.

<a id="Source"></a>

## Source

[examples/jsm/lines/LineMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lines/LineMaterial.js)
