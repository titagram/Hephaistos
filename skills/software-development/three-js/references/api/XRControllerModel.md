> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRControllerModel.html.md) · [API online](https://threejs.org/docs/pages/XRControllerModel.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="XRControllerModel"></a>

# XRControllerModel

Represents a XR controller model.

<a id="Constructor"></a>

## Constructor

### new XRControllerModel()

Constructs a new XR controller model.

<a id="Properties"></a>

## Properties

<a id="envMap"></a>

### .envMap : Texture

The controller's environment map.

Default is `null`.

<a id="motionController"></a>

### .motionController : MotionController

The motion controller.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setEnvironmentMap"></a>

### .setEnvironmentMap( envMap : Texture ) : XRControllerModel

Sets an environment map that is applied to the controller model.

**envMap**

The environment map to apply.

**Returns:** A reference to this instance.

<a id="updateMatrixWorld"></a>

### .updateMatrixWorld( force : boolean )

Overwritten with a custom implementation. Polls data from the XRInputSource and updates the model's components to match the real world data.

**force**

When set to `true`, a recomputation of world matrices is forced even when [Object3D#matrixWorldAutoUpdate](Object3D.md#matrixWorldAutoUpdate) is set to `false`.

Default is `false`.

**Overrides:** [Object3D#updateMatrixWorld](Object3D.md#updateMatrixWorld)

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRControllerModelFactory.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRControllerModelFactory.js)
