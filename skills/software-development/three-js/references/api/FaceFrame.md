> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FaceFrame.html.md) · [API online](https://threejs.org/docs/pages/FaceFrame.html)

<a id="FaceFrame"></a>

# FaceFrame

A face's local ( u along edge, v up, n outward ) frame in world space.

<a id="Constructor"></a>

## Constructor

### new FaceFrame()

<a id="Methods"></a>

## Methods

### .bays()

How many bays of `bayWidth` fit, with the remainder split into end margins.

### .matrix()

Places a piece authored in the canonical local frame ( x across, y up, z outward ).

<a id="Source"></a>

## Source

[examples/jsm/generators/city/SkyscraperGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/city/SkyscraperGenerator.js)
