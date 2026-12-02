> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ParametricGeometry.html.md) · [API online](https://threejs.org/docs/pages/ParametricGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="ParametricGeometry"></a>

# ParametricGeometry

This class can be used to generate a geometry based on a parametric surface.

Reference: [Mesh Generation with Python](https://prideout.net/blog/old/blog/index.html@p=44.html)

## Code Example

```js
const geometry = new ParametricGeometry( klein, 25, 25 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const klein = new THREE.Mesh( geometry, material );
scene.add( klein );
```

<a id="Import"></a>

## Import

ParametricGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ParametricGeometry } from 'three/addons/geometries/ParametricGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new ParametricGeometry( func : ParametricGeometry~Func, slices : number, stacks : number )

Constructs a new parametric geometry.

**func**

The parametric function. Default is a function that generates a curved plane surface.

**slices**

The number of slices to use for the parametric function.

Default is `8`.

**stacks**

The stacks of slices to use for the parametric function.

Default is `8`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

## Type Definitions

<a id="Func"></a>

### .Func( u : number, v : number, target : Vector3 )

Parametric function definition of `ParametricGeometry`.

**u**

The `u` coordinate on the surface in the range `[0,1]`.

**v**

The `v` coordinate on the surface in the range `[0,1]`.

**target**

The target vector that is used to store the method's result.

<a id="Source"></a>

## Source

[examples/jsm/geometries/ParametricGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/ParametricGeometry.js)
