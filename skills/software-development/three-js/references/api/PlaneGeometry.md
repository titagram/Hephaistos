> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PlaneGeometry.html.md) · [API online](https://threejs.org/docs/pages/PlaneGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="PlaneGeometry"></a>

# PlaneGeometry

A geometry class for representing a plane.

## Code Example

```js
const geometry = new THREE.PlaneGeometry( 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00, side: THREE.DoubleSide } );
const plane = new THREE.Mesh( geometry, material );
scene.add( plane );
```

<a id="Constructor"></a>

## Constructor

### new PlaneGeometry( width : number, height : number, widthSegments : number, heightSegments : number )

Constructs a new plane geometry.

**width**

The width along the X axis.

Default is `1`.

**height**

The height along the Y axis

Default is `1`.

**widthSegments**

The number of segments along the X axis.

Default is `1`.

**heightSegments**

The number of segments along the Y axis.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object ) : PlaneGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[src/geometries/PlaneGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/PlaneGeometry.js)
