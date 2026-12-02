> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRControllerModelFactory.html.md) · [API online](https://threejs.org/docs/pages/XRControllerModelFactory.html)

<a id="XRControllerModelFactory"></a>

# XRControllerModelFactory

Allows to create controller models for WebXR controllers that can be added as a visual representation to your scene. `XRControllerModelFactory` will automatically fetch controller models that match what the user is holding as closely as possible. The models should be attached to the object returned from getControllerGrip in order to match the orientation of the held device.

This module depends on the [motion-controllers](https://github.com/immersive-web/webxr-input-profiles/blob/main/packages/motion-controllers/README.md) third-part library.

## Code Example

```js
const controllerModelFactory = new XRControllerModelFactory();
const controllerGrip = renderer.xr.getControllerGrip( 0 );
controllerGrip.add( controllerModelFactory.createControllerModel( controllerGrip ) );
scene.add( controllerGrip );
```

<a id="Import"></a>

## Import

XRControllerModelFactory is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';
```

<a id="Constructor"></a>

## Constructor

### new XRControllerModelFactory( gltfLoader : GLTFLoader, onLoad : function )

Constructs a new XR controller model factory.

**gltfLoader**

A glTF loader that is used to load controller models.

Default is `null`.

**onLoad**

A callback that is executed when a controller model has been loaded.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="gltfLoader"></a>

### .gltfLoader : GLTFLoader

A glTF loader that is used to load controller models.

Default is `null`.

<a id="onLoad"></a>

### .onLoad : function

A callback that is executed when a controller model has been loaded.

Default is `null`.

<a id="path"></a>

### .path : string

The path to the model repository.

<a id="Methods"></a>

## Methods

<a id="createControllerModel"></a>

### .createControllerModel( controller : Group ) : XRControllerModel

Creates a controller model for the given WebXR controller.

**controller**

The controller.

**Returns:** The XR controller model.

<a id="setPath"></a>

### .setPath( path : string ) : XRControllerModelFactory

Sets the path to the model repository.

**path**

The path to set.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRControllerModelFactory.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRControllerModelFactory.js)
