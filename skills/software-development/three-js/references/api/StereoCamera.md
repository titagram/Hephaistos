> Three.js r187 · Core / Cameras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StereoCamera.html.md) · [API online](https://threejs.org/docs/pages/StereoCamera.html)

<a id="StereoCamera"></a>

# StereoCamera

A special type of camera that uses two perspective cameras with stereoscopic projection. Can be used for rendering stereo effects like [3D Anaglyph](https://en.wikipedia.org/wiki/Anaglyph_3D) or [Parallax Barrier](https://en.wikipedia.org/wiki/parallax_barrier).

<a id="Constructor"></a>

## Constructor

### new StereoCamera()

Constructs a new stereo camera.

<a id="Properties"></a>

## Properties

<a id="aspect"></a>

### .aspect : number

The aspect.

Default is `1`.

<a id="cameraL"></a>

### .cameraL : PerspectiveCamera

The camera representing the left eye. This is added to layer `1` so objects to be rendered by the left camera must also be added to this layer.

<a id="cameraR"></a>

### .cameraR : PerspectiveCamera

The camera representing the right eye. This is added to layer `2` so objects to be rendered by the right camera must also be added to this layer.

<a id="eyeSep"></a>

### .eyeSep : number

The eye separation which represents the distance between the left and right camera.

Default is `0.064`.

<a id="type"></a>

### .type : string (readonly)

The type property is used for detecting the object type in context of serialization/deserialization.

<a id="Methods"></a>

## Methods

<a id="update"></a>

### .update( camera : PerspectiveCamera )

Updates the stereo camera based on the given perspective camera.

**camera**

The perspective camera.

<a id="Source"></a>

## Source

[src/cameras/StereoCamera.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/cameras/StereoCamera.js)
