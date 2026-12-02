> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Line.html.md) · [API online](https://threejs.org/docs/pages/Line.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Line"></a>

# Line

A continuous line. The line are rendered by connecting consecutive vertices with straight lines.

## Code Example

```js
const material = new THREE.LineBasicMaterial( { color: 0x0000ff } );
const points = [];
points.push( new THREE.Vector3( - 10, 0, 0 ) );
points.push( new THREE.Vector3( 0, 10, 0 ) );
points.push( new THREE.Vector3( 10, 0, 0 ) );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const line = new THREE.Line( geometry, material );
scene.add( line );
```

<a id="Constructor"></a>

## Constructor

### new Line( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new line.

**geometry**

The line geometry.

**material**

The line material.

<a id="Properties"></a>

## Properties

<a id="geometry"></a>

### .geometry : BufferGeometry

The line geometry.

<a id="isLine"></a>

### .isLine : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="material"></a>

### .material : Material | Array.<Material>

The line material.

Default is `LineBasicMaterial`.

<a id="morphTargetDictionary"></a>

### .morphTargetDictionary : Object.<string, number> | undefined

A dictionary representing the morph targets in the geometry. The key is the morph targets name, the value its attribute index. This member is `undefined` by default and only set when morph targets are detected in the geometry.

Default is `undefined`.

<a id="morphTargetInfluences"></a>

### .morphTargetInfluences : Array.<number> | undefined

An array of weights typically in the range `[0,1]` that specify how much of the morph is applied. This member is `undefined` by default and only set when morph targets are detected in the geometry.

Default is `undefined`.

<a id="Methods"></a>

## Methods

<a id="computeLineDistances"></a>

### .computeLineDistances() : Line

Computes an array of distance values which are necessary for rendering dashed lines. For each vertex in the geometry, the method calculates the cumulative length from the current point to the very beginning of the line.

**Returns:** A reference to this line.

<a id="intersectsFrustum"></a>

### .intersectsFrustum( frustum : Frustum | FrustumArray ) : boolean

Returns `true` if this line intersects the given frustum.

**frustum**

The frustum to test.

**Overrides:** [Object3D#intersectsFrustum](Object3D.md#intersectsFrustum)

**Returns:** Whether this line intersects the given frustum or not.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and this line.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Object3D#raycast](Object3D.md#raycast)

<a id="updateMorphTargets"></a>

### .updateMorphTargets()

Sets the values of [Line#morphTargetDictionary](#morphTargetDictionary) and [Line#morphTargetInfluences](#morphTargetInfluences) to make sure existing morph targets can influence this 3D object.

<a id="Source"></a>

## Source

[src/objects/Line.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Line.js)
