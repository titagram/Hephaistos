> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/XRHandModelFactory.html.md) · [API online](https://threejs.org/docs/pages/XRHandModelFactory.html)

<a id="XRHandModelFactory"></a>

# XRHandModelFactory

Similar to [XRControllerModelFactory](XRControllerModelFactory.md), this class allows to create hand models for WebXR controllers that can be added as a visual representation to your scene.

## Code Example

```js
const handModelFactory = new XRHandModelFactory();
const hand = renderer.xr.getHand( 0 );
hand.add( handModelFactory.createHandModel( hand ) );
scene.add( hand );
```

<a id="Import"></a>

## Import

XRHandModelFactory is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { XRHandModelFactory } from 'three/addons/webxr/XRHandModelFactory.js';
```

<a id="Constructor"></a>

## Constructor

### new XRHandModelFactory( gltfLoader : GLTFLoader, onLoad : function )

Constructs a new XR hand model factory.

**gltfLoader**

A glTF loader that is used to load hand models.

Default is `null`.

**onLoad**

A callback that is executed when a hand model has been loaded.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="gltfLoader"></a>

### .gltfLoader : GLTFLoader

A glTF loader that is used to load hand models.

Default is `null`.

<a id="onLoad"></a>

### .onLoad : function

A callback that is executed when a hand model has been loaded.

Default is `null`.

<a id="path"></a>

### .path : string

The path to the model repository.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="createHandModel"></a>

### .createHandModel( controller : Group, profile : 'spheres' | 'boxes' | 'mesh' ) : XRHandModel

Creates a controller model for the given WebXR hand controller.

**controller**

The hand controller.

**profile**

The model profile that defines the model type.

**Returns:** The XR hand model.

<a id="setPath"></a>

### .setPath( path : string ) : XRHandModelFactory

Sets the path to the hand model repository.

**path**

The path to set.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[examples/jsm/webxr/XRHandModelFactory.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/XRHandModelFactory.js)
