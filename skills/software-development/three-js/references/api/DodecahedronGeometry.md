> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DodecahedronGeometry.html.md) · [API online](https://threejs.org/docs/pages/DodecahedronGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry → PolyhedronGeometry →*

<a id="DodecahedronGeometry"></a>

# DodecahedronGeometry

A geometry class for representing a dodecahedron.

## Code Example

```js
const geometry = new THREE.DodecahedronGeometry();
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const dodecahedron = new THREE.Mesh( geometry, material );
scene.add( dodecahedron );
```

<a id="Constructor"></a>

## Constructor

### new DodecahedronGeometry( radius : number, detail : number )

Constructs a new dodecahedron geometry.

**radius**

Radius of the dodecahedron.

Default is `1`.

**detail**

Setting this to a value greater than `0` adds vertices making it no longer a dodecahedron.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

**Overrides:** [PolyhedronGeometry#parameters](PolyhedronGeometry.md#parameters)

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object ) : DodecahedronGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[src/geometries/DodecahedronGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/DodecahedronGeometry.js)
