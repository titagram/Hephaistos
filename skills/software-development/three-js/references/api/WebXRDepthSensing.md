> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebXRDepthSensing.html.md) · [API online](https://threejs.org/docs/pages/WebXRDepthSensing.html)

<a id="WebXRDepthSensing"></a>

# WebXRDepthSensing

A XR module that manages the access to the Depth Sensing API.

<a id="Constructor"></a>

## Constructor

### new WebXRDepthSensing()

Constructs a new depth sensing module.

<a id="Properties"></a>

## Properties

<a id="depthFar"></a>

### .depthFar : number

The depth near far.

<a id="depthNear"></a>

### .depthNear : number

The depth near value.

<a id="mesh"></a>

### .mesh : Mesh

A plane mesh for visualizing the depth texture.

<a id="texture"></a>

### .texture : ExternalTexture

An opaque texture representing the depth of the user's environment.

<a id="Methods"></a>

## Methods

<a id="getDepthTexture"></a>

### .getDepthTexture() : ExternalTexture

Returns a texture representing the depth of the user's environment.

**Returns:** The depth texture.

<a id="getMesh"></a>

### .getMesh( cameraXR : ArrayCamera ) : Mesh

Returns a plane mesh that visualizes the depth texture.

**cameraXR**

The XR camera.

**Returns:** The plane mesh.

<a id="init"></a>

### .init( depthData : XRWebGLDepthInformation, renderState : XRRenderState )

Inits the depth sensing module

**depthData**

The XR depth data.

**renderState**

The XR render state.

### .reset()

Resets the module

<a id="Source"></a>

## Source

[src/renderers/webxr/WebXRDepthSensing.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/webxr/WebXRDepthSensing.js)
