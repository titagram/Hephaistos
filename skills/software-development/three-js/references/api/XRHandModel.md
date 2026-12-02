> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRHandModel.html.md) · [API online](https://threejs.org/docs/pages/XRHandModel.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="XRHandModel"></a>

# XRHandModel

Represents a XR hand model.

<a id="Constructor"></a>

## Constructor

### new XRHandModel( controller : Group )

Constructs a new XR hand model.

**controller**

The hand controller.

<a id="Properties"></a>

## Properties

<a id="controller"></a>

### .controller : Group

The hand controller.

<a id="envMap"></a>

### .envMap : Texture

The controller's environment map.

Default is `null`.

<a id="mesh"></a>

### .mesh : Mesh

The model mesh.

Default is `null`.

<a id="motionController"></a>

### .motionController : MotionController

The motion controller.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="updateMatrixWorld"></a>

### .updateMatrixWorld( force : boolean )

Overwritten with a custom implementation. Makes sure the motion controller updates the mesh.

**force**

When set to `true`, a recomputation of world matrices is forced even when [Object3D#matrixWorldAutoUpdate](Object3D.md#matrixWorldAutoUpdate) is set to `false`.

Default is `false`.

**Overrides:** [Object3D#updateMatrixWorld](Object3D.md#updateMatrixWorld)

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRHandModelFactory.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRHandModelFactory.js)
