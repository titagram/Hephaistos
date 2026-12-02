> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TorusGeometry.html.md) · [API online](https://threejs.org/docs/pages/TorusGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="TorusGeometry"></a>

# TorusGeometry

A geometry class for representing an torus.

## Code Example

```js
const geometry = new THREE.TorusGeometry( 10, 3, 16, 100 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const torus = new THREE.Mesh( geometry, material );
scene.add( torus );
```

<a id="Constructor"></a>

## Constructor

### new TorusGeometry( radius : number, tube : number, radialSegments : number, tubularSegments : number, arc : number, thetaStart : number, thetaLength : number )

Constructs a new torus geometry.

**radius**

Radius of the torus, from the center of the torus to the center of the tube.

Default is `1`.

**tube**

Radius of the tube. Must be smaller than `radius`.

Default is `0.4`.

**radialSegments**

The number of radial segments.

Default is `12`.

**tubularSegments**

The number of tubular segments.

Default is `48`.

**arc**

Central angle in radians.

Default is `Math.PI*2`.

**thetaStart**

Start of the tubular sweep in radians.

Default is `0`.

**thetaLength**

Length of the tubular sweep in radians.

Default is `Math.PI*2`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

## Static Methods

<a id="fromJSON"></a>

### .fromJSON( data : Object ) : TorusGeometry

Factory method for creating an instance of this class from the given JSON object.

**data**

A JSON object representing the serialized geometry.

**Returns:** A new instance.

<a id="Source"></a>

## Source

[src/geometries/TorusGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/TorusGeometry.js)
