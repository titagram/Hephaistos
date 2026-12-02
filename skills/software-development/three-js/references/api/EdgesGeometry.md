> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EdgesGeometry.html.md) · [API online](https://threejs.org/docs/pages/EdgesGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="EdgesGeometry"></a>

# EdgesGeometry

Can be used as a helper object to view the edges of a geometry.

Note: It is not yet possible to serialize/deserialize instances of this class.

## Code Example

```js
const geometry = new THREE.BoxGeometry();
const edges = new THREE.EdgesGeometry( geometry );
const line = new THREE.LineSegments( edges );
scene.add( line );
```

<a id="Constructor"></a>

## Constructor

### new EdgesGeometry( geometry : BufferGeometry, thresholdAngle : number )

Constructs a new edges geometry.

**geometry**

The geometry.

Default is `null`.

**thresholdAngle**

An edge is only rendered if the angle (in degrees) between the face normals of the adjoining faces exceeds this value.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

<a id="Source"></a>

## Source

[src/geometries/EdgesGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/EdgesGeometry.js)
