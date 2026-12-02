> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRHandPrimitiveModel.html.md) · [API online](https://threejs.org/docs/pages/XRHandPrimitiveModel.html)

<a id="XRHandPrimitiveModel"></a>

# XRHandPrimitiveModel

Represents one of the hand model types [XRHandModelFactory](XRHandModelFactory.md) might produce depending on the selected profile. `XRHandPrimitiveModel` represents a hand with sphere or box primitives according to the selected `primitive` option.

<a id="Import"></a>

## Import

XRHandPrimitiveModel is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRHandPrimitiveModel } from 'three/addons/webxr/XRHandPrimitiveModel.js';
```

<a id="Constructor"></a>

## Constructor

### new XRHandPrimitiveModel( handModel : XRHandModel, controller : Group, path : string, handedness : XRHandedness, options : XRHandPrimitiveModel~Options )

Constructs a new XR hand primitive model.

**handModel**

The hand model.

**controller**

The WebXR controller.

**path**

The model path.

**handedness**

The handedness of the XR input source.

**options**

The model options.

<a id="Properties"></a>

## Properties

<a id="controller"></a>

### .controller : Group

The WebXR controller.

<a id="envMap"></a>

### .envMap : Texture

The model's environment map.

Default is `null`.

<a id="handModel"></a>

### .handModel : XRHandModel

The hand model.

<a id="Methods"></a>

## Methods

<a id="updateMesh"></a>

### .updateMesh()

Updates the mesh based on the tracked XR joints data.

## Type Definitions

<a id="Options"></a>

### .Options

Constructor options of `XRHandPrimitiveModel`.

**primitive**  
'box' | 'sphere'

The primitive type.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRHandPrimitiveModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRHandPrimitiveModel.js)
