> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowMesh.html.md) · [API online](https://threejs.org/docs/pages/ShadowMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="ShadowMesh"></a>

# ShadowMesh

A Shadow Mesh that follows a shadow-casting mesh in the scene, but is confined to a single plane. This technique can be used as a very performant alternative to classic shadow mapping. However, it has serious limitations like:

*   Shadows can only be casted on flat planes.
*   No soft shadows support.

## Code Example

```js
const cubeShadow = new ShadowMesh( cube );
scene.add( cubeShadow );
```

<a id="Import"></a>

## Import

ShadowMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ShadowMesh } from 'three/addons/objects/ShadowMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new ShadowMesh( mesh : Mesh )

Constructs a new shadow mesh.

**mesh**

The shadow-casting reference mesh.

<a id="Properties"></a>

## Properties

<a id="frustumCulled"></a>

### .frustumCulled : boolean

Overwritten to disable view-frustum culling by default.

Default is `false`.

**Overrides:** [Mesh#frustumCulled](https://threejs.org/docs/pages/Mesh.html#frustumCulled)

<a id="isShadowMesh"></a>

### .isShadowMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="matrixAutoUpdate"></a>

### .matrixAutoUpdate : boolean

Overwritten to disable automatic matrix update. The local matrix is computed manually in [ShadowMesh#update](#update).

Default is `false`.

**Overrides:** [Mesh#matrixAutoUpdate](https://threejs.org/docs/pages/Mesh.html#matrixAutoUpdate)

<a id="meshMatrix"></a>

### .meshMatrix : Matrix4

Represent the world matrix of the reference mesh.

<a id="Methods"></a>

## Methods

<a id="update"></a>

### .update( plane : Plane, lightPosition4D : Vector4 )

Updates the shadow mesh so it follows its shadow-casting reference mesh.

**plane**

The plane onto the shadow mesh is projected.

**lightPosition4D**

The light position.

<a id="Source"></a>

## Source

[examples/jsm/objects/ShadowMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/ShadowMesh.js)
