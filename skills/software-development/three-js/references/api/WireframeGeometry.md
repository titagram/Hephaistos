> Three.js r187 · Core / Geometries · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WireframeGeometry.html.md) · [API online](https://threejs.org/docs/pages/WireframeGeometry.html)

*Inheritance: EventDispatcher → BufferGeometry →*

<a id="WireframeGeometry"></a>

# WireframeGeometry

Can be used as a helper object to visualize a geometry as a wireframe.

Note: It is not yet possible to serialize/deserialize instances of this class.

## Code Example

```js
const geometry = new THREE.SphereGeometry();
const wireframe = new THREE.WireframeGeometry( geometry );
const line = new THREE.LineSegments( wireframe );
line.material.depthWrite = false;
line.material.opacity = 0.25;
line.material.transparent = true;
scene.add( line );
```

<a id="Constructor"></a>

## Constructor

### new WireframeGeometry( geometry : BufferGeometry )

Constructs a new wireframe geometry.

**geometry**

The geometry.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="parameters"></a>

### .parameters : Object

Holds the constructor parameters that have been used to generate the geometry. Any modification after instantiation does not change the geometry.

<a id="Source"></a>

## Source

[src/geometries/WireframeGeometry.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/geometries/WireframeGeometry.js)
