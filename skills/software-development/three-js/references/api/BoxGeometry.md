> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BoxGeometry.html.md) · [API online](https://threejs.org/docs/pages/BoxGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="BoxGeometry"></a>

# BoxGeometry

A geometry class for a rectangular cuboid with a given width, height, and depth. On creation, the cuboid is centred on the origin, with each edge parallel to one of the axes.

## Code Example

```js
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```

<a id="Constructor"></a>

## Constructor

### new BoxGeometry( width : number, height : number, depth : number, widthSegments : number, heightSegments : number, depthSegments : number )

Constructs a new box geometry.

**width**

The width. That is, the length of the edges parallel to the X axis.

Default is `1`.

**height**

The height. That is, the length of the edges parallel to the Y axis.

Default is `1`.

**depth**

The depth. That is, the length of the edges parallel to the Z axis.

Default is `1`.

**widthSegments**

Number of segmented rectangular faces along the width of the sides.

Default is `1`.

**heightSegments**

Number of segmented rectangular faces along the height of the sides.

Default is `1`.

**depthSegments**

Number of segmented rectangular faces along the depth of the sides.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object ) : BoxGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[src/geometries/BoxGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/BoxGeometry.js)
