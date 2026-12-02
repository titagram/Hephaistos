> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-ParametricFunctions.html.md) · [API online](https://threejs.org/docs/pages/module-ParametricFunctions.html)

<a id="ParametricFunctions"></a>

# ParametricFunctions

<a id="Import"></a>

## Import

ParametricFunctions is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as ParametricFunctions from 'three/addons/geometries/ParametricFunctions.js';
```

<a id="Methods"></a>

## Methods

<a id="klein"></a>

### .klein( v : number, u : number, target : Vector3 ) (inner)

A parametric function representing the Klein bottle.

**v**

The `v` coordinate on the surface in the range `[0,1]`.

**u**

The `u` coordinate on the surface in the range `[0,1]`.

**target**

The target vector that is used to store the method's result.

<a id="mobius"></a>

### .mobius( u : number, t : number, target : Vector3 ) (inner)

A parametric function representing a flat mobius strip.

**u**

The `u` coordinate on the surface in the range `[0,1]`.

**t**

The `v` coordinate on the surface in the range `[0,1]`.

**target**

The target vector that is used to store the method's result.

<a id="mobius3d"></a>

### .mobius3d( u : number, t : number, target : Vector3 ) (inner)

A parametric function representing a volumetric mobius strip.

**u**

The `u` coordinate on the surface in the range `[0,1]`.

**t**

The `v` coordinate on the surface in the range `[0,1]`.

**target**

The target vector that is used to store the method's result.

<a id="plane"></a>

### .plane( u : number, v : number, target : Vector3 ) (inner)

A parametric function representing a flat plane.

**u**

The `u` coordinate on the surface in the range `[0,1]`.

**v**

The `v` coordinate on the surface in the range `[0,1]`.

**target**

The target vector that is used to store the method's result.

<a id="Source"></a>

## Source

[examples/jsm/geometries/ParametricFunctions.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/ParametricFunctions.js)
