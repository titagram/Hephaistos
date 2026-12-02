> Three.js r187 · Addons / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RoundedBoxGeometry.html.md) · [API online](https://threejs.org/docs/pages/RoundedBoxGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry → BoxGeometry →*

<a id="RoundedBoxGeometry"></a>

# RoundedBoxGeometry

A special type of box geometry with rounded corners and edges.

## Code Example

```js
const geometry = new RoundedBoxGeometry();
const material = new THREE.MeshStandardMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```

<a id="Import"></a>

## Import

RoundedBoxGeometry is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
```

<a id="Constructor"></a>

## Constructor

### new RoundedBoxGeometry( width : number, height : number, depth : number, segments : number, radius : number )

Constructs a new rounded box geometry.

**width**

The width. That is, the length of the edges parallel to the X axis.

Default is `1`.

**height**

The height. That is, the length of the edges parallel to the Y axis.

Default is `1`.

**depth**

The depth. That is, the length of the edges parallel to the Z axis.

Default is `1`.

**segments**

Number of segments that form the rounded corners.

Default is `2`.

**radius**

The radius of the rounded corners.

Default is `0.1`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

**Overrides:** [BoxGeometry#parameters](BoxGeometry.md#parameters)

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object ) : RoundedBoxGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[examples/jsm/geometries/RoundedBoxGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/geometries/RoundedBoxGeometry.js)
