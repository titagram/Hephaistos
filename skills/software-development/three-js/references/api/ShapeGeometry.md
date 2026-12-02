> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShapeGeometry.html.md) · [API online](https://threejs.org/docs/pages/ShapeGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="ShapeGeometry"></a>

# ShapeGeometry

Creates an one-sided polygonal geometry from one or more path shapes.

## Code Example

```js
const arcShape = new THREE.Shape()
	.moveTo( 5, 1 )
	.absarc( 1, 1, 4, 0, Math.PI * 2, false );
const geometry = new THREE.ShapeGeometry( arcShape );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00, side: THREE.DoubleSide } );
const mesh = new THREE.Mesh( geometry, material ) ;
scene.add( mesh );
```

<a id="Constructor"></a>

## Constructor

### new ShapeGeometry( shapes : Shape | Array.<Shape>, curveSegments : number )

Constructs a new shape geometry.

**shapes**

A shape or an array of shapes.

**curveSegments**

Number of segments per shape.

Default is `12`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object, shapes : Array.<Shape> ) : ShapeGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**shapes**

An array of shapes.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[src/geometries/ShapeGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/ShapeGeometry.js)
