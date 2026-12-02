> Three.js r187 · Core / Cameras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Camera.html.md) · [API online](https://threejs.org/docs/pages/Camera.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Camera"></a>

# Camera

Abstract base class for cameras. This class should always be inherited when you build a new camera.

<a id="Constructor"></a>

## Constructor

### new Camera() (abstract)

Constructs a new camera.

<a id="Properties"></a>

## Properties

<a id="coordinateSystem"></a>

### .coordinateSystem : WebGLCoordinateSystem | WebGPUCoordinateSystem

The coordinate system in which the camera is used.

<a id="isCamera"></a>

### .isCamera : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="matrixWorldInverse"></a>

### .matrixWorldInverse : Matrix4

The inverse of the camera's world matrix.

<a id="projectionMatrix"></a>

### .projectionMatrix : Matrix4

The camera's projection matrix.

<a id="projectionMatrixInverse"></a>

### .projectionMatrixInverse : Matrix4

The inverse of the camera's projection matrix.

<a id="reversedDepth"></a>

### .reversedDepth : boolean

The flag that indicates whether the camera uses a reversed depth buffer.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="getWorldDirection"></a>

### .getWorldDirection( target : Vector3 ) : Vector3

Returns a vector representing the ("look") direction of the 3D object in world space.

This method is overwritten since cameras have a different forward vector compared to other 3D objects. A camera looks down its local, negative z-axis by default.

**target**

The target vector the result is stored to.

**Overrides:** [Object3D#getWorldDirection](Object3D.md#getWorldDirection)

**Returns:** The 3D object's direction in world space.

<a id="Source"></a>

## Source

[src/cameras/Camera.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/cameras/Camera.js)
