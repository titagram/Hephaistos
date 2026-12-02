> Three.js r187 · Addons / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CCDIKHelper.html.md) · [API online](https://threejs.org/docs/pages/CCDIKHelper.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="CCDIKHelper"></a>

# CCDIKHelper

Helper for visualizing IK bones.

<a id="Import"></a>

## Import

CCDIKHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CCDIKHelper } from 'three/addons/animation/CCDIKSolver.js';
```

<a id="Constructor"></a>

## Constructor

### new CCDIKHelper( mesh : SkinnedMesh, iks : Array.<CCDIKSolver~IK>, sphereSize : number )

**mesh**

The skinned mesh.

**iks**

The IK objects.

Default is `[]`.

**sphereSize**

The sphere size.

Default is `0.25`.

<a id="Properties"></a>

## Properties

<a id="effectorSphereMaterial"></a>

### .effectorSphereMaterial : MeshBasicMaterial

The material for the effector spheres.

<a id="iks"></a>

### .iks : Array.<CCDIKSolver~IK>

The IK objects.

<a id="lineMaterial"></a>

### .lineMaterial : LineBasicMaterial

A global line material.

<a id="linkSphereMaterial"></a>

### .linkSphereMaterial : MeshBasicMaterial

The material for the link spheres.

<a id="root"></a>

### .root : SkinnedMesh

The skinned mesh this helper refers to.

<a id="sphereGeometry"></a>

### .sphereGeometry : SphereGeometry

The helpers sphere geometry.

<a id="targetSphereMaterial"></a>

### .targetSphereMaterial : MeshBasicMaterial

The material for the target spheres.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Object3D#dispose](Object3D.md#dispose)

<a id="Source"></a>

## Source

[examples/jsm/animation/CCDIKSolver.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/animation/CCDIKSolver.js)
