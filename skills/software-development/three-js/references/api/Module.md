> Three.js r187 · Addons / Inspector · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Module.html.md) · [API online](https://threejs.org/docs/pages/Module.html)

<a id="Module"></a>

# Module

Module.js - Base class for LUT 3D Generator Card Modules

<a id="Constructor"></a>

## Constructor

### new Module()

<a id="Classes"></a>

## Classes

[Module](Module.md)

<a id="Methods"></a>

## Methods

<a id="apply"></a>

### .apply( buffer : Float32Array, size : number ) : Float32Array

Applies module transformation directly onto a Float32Array 3D LUT buffer.

**buffer**

Buffer of size x size x size x 4 RGBA elements

**size**

LUT grid dimension

<a id="applyPixel"></a>

### .applyPixel()

Transforms a single RGB color pixel (0..1 range) into a reusable target array. Virtual method to be overridden by sub-classes.

<a id="createCardHeader"></a>

### .createCardHeader()

Helper to create standard card header with title, reset button, and optional remove button.

<a id="createSliderControl"></a>

### .createSliderControl()

Helper to create parameter box with label, draggable number input, and range slider.

<a id="Source"></a>

## Source

[examples/jsm/inspector/extensions/color-grading/modules/Module.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/inspector/extensions/color-grading/modules/Module.js)
