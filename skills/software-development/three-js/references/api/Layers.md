> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Layers.html.md) · [API online](https://threejs.org/docs/pages/Layers.html)

<a id="Layers"></a>

# Layers

A layers object assigns an 3D object to 1 or more of 32 layers numbered `0` to `31` - internally the layers are stored as a bit mask\], and by default all 3D objects are a member of layer `0`.

This can be used to control visibility - an object must share a layer with a camera to be visible when that camera's view is rendered.

All classes that inherit from [Object3D](Object3D.md) have an `layers` property which is an instance of this class.

<a id="Constructor"></a>

## Constructor

### new Layers()

Constructs a new layers instance, with membership initially set to layer `0`.

<a id="Properties"></a>

## Properties

<a id="mask"></a>

### .mask : number

A bit mask storing which of the 32 layers this layers object is currently a member of.

<a id="Methods"></a>

## Methods

<a id="disable"></a>

### .disable( layer : number )

Removes membership of the given layer.

**layer**

The layer to enable.

<a id="disableAll"></a>

### .disableAll()

Removes the membership from all layers.

<a id="enable"></a>

### .enable( layer : number )

Adds membership of the given layer.

**layer**

The layer to enable.

<a id="enableAll"></a>

### .enableAll()

Adds membership to all layers.

<a id="isEnabled"></a>

### .isEnabled( layer : number ) : boolean

Returns `true` if the given layer is enabled.

**layer**

The layer to test.

**Returns:** Whether the given layer is enabled or not.

<a id="set"></a>

### .set( layer : number )

Sets membership to the given layer, and remove membership all other layers.

**layer**

The layer to set.

<a id="test"></a>

### .test( layers : Layers ) : boolean

Returns `true` if this and the given layers object have at least one layer in common.

**layers**

The layers to test.

**Returns:** Whether this and the given layers object have at least one layer in common or not.

<a id="toggle"></a>

### .toggle( layer : number )

Toggles the membership of the given layer.

**layer**

The layer to toggle.

<a id="Source"></a>

## Source

[src/core/Layers.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/Layers.js)
