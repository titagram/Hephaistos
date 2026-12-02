> Three.js r187 · Core / Cameras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ArrayCamera.html.md) · [API online](https://threejs.org/docs/pages/ArrayCamera.html)

*Inheritance: EventDispatcher → Object3D → Camera → PerspectiveCamera →*

<a id="ArrayCamera"></a>

# ArrayCamera

This type of camera can be used in order to efficiently render a scene with a predefined set of cameras. This is an important performance aspect for rendering VR scenes.

An instance of `ArrayCamera` always has an array of sub cameras. It's mandatory to define for each sub camera the `viewport` property which determines the part of the viewport that is rendered with this camera.

<a id="Constructor"></a>

## Constructor

### new ArrayCamera( array : Array.<PerspectiveCamera> )

Constructs a new array camera.

**array**

An array of perspective sub cameras.

Default is `[]`.

<a id="Properties"></a>

## Properties

<a id="cameras"></a>

### .cameras : Array.<PerspectiveCamera>

An array of perspective sub cameras.

<a id="isArrayCamera"></a>

### .isArrayCamera : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="isMultiViewCamera"></a>

### .isMultiViewCamera : boolean (readonly)

Whether this camera is used with multiview rendering or not.

Default is `false`.

<a id="perCameraFrustumCulled"></a>

### .perCameraFrustumCulled : boolean

Whether 3D objects are frustum culled per sub camera or not.

Since this requires an additional frustum test per sub camera, it should only be enabled when the frustums of the sub cameras barely overlap. The property has no effect with multiview rendering.

Default is `false`.

<a id="Source"></a>

## Source

[src/cameras/ArrayCamera.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/cameras/ArrayCamera.js)
