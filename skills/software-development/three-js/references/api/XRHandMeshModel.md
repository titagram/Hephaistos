> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRHandMeshModel.html.md) · [API online](https://threejs.org/docs/pages/XRHandMeshModel.html)

<a id="XRHandMeshModel"></a>

# XRHandMeshModel

Represents one of the hand model types [XRHandModelFactory](XRHandModelFactory.md) might produce depending on the selected profile. `XRHandMeshModel` represents a hand with a custom asset.

<a id="Import"></a>

## Import

XRHandMeshModel is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRHandMeshModel } from 'three/addons/webxr/XRHandMeshModel.js';
```

<a id="Constructor"></a>

## Constructor

### new XRHandMeshModel( handModel : XRHandModel, controller : Group, path : string, handedness : XRHandedness, loader : Loader, onLoad : function, customCache : Object )

Constructs a new XR hand mesh model.

**handModel**

The hand model.

**controller**

The WebXR controller.

**path**

The model path.

**handedness**

The handedness of the XR input source.

**loader**

The loader. If not provided, an instance of `GLTFLoader` will be used to load models.

Default is `null`.

**onLoad**

A callback that is executed when a controller model has been loaded.

Default is `null`.

**customCache**

An optional shared cache object for storing and reusing loaded assets across instances.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="bones"></a>

### .bones : Array.<Bone>

An array of bones representing the bones of the hand skeleton.

<a id="controller"></a>

### .controller : Group

The WebXR controller.

<a id="handModel"></a>

### .handModel : XRHandModel

The hand model.

<a id="Methods"></a>

## Methods

<a id="updateMesh"></a>

### .updateMesh()

Updates the mesh based on the tracked XR joints data.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRHandMeshModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRHandMeshModel.js)
