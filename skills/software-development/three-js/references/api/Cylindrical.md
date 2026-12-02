> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Cylindrical.html.md) · [API online](https://threejs.org/docs/pages/Cylindrical.html)

<a id="Cylindrical"></a>

# Cylindrical

This class can be used to represent points in 3D space as [Cylindrical coordinates](https://en.wikipedia.org/wiki/Cylindrical_coordinate_system).

<a id="Constructor"></a>

## Constructor

### new Cylindrical( radius : number, theta : number, y : number )

Constructs a new cylindrical.

**radius**

The distance from the origin to a point in the x-z plane.

Default is `1`.

**theta**

A counterclockwise angle in the x-z plane measured in radians from the positive z-axis.

Default is `0`.

**y**

The height above the x-z plane.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="radius"></a>

### .radius : number

The distance from the origin to a point in the x-z plane.

Default is `1`.

<a id="theta"></a>

### .theta : number

A counterclockwise angle in the x-z plane measured in radians from the positive z-axis.

Default is `0`.

<a id="y"></a>

### .y : number

The height above the x-z plane.

Default is `0`.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : Cylindrical

Returns a new cylindrical with copied values from this instance.

**Returns:** A clone of this instance.

<a id="copy"></a>

### .copy( other : Cylindrical ) : Cylindrical

Copies the values of the given cylindrical to this instance.

**other**

The cylindrical to copy.

**Returns:** A reference to this cylindrical.

<a id="set"></a>

### .set( radius : number, theta : number, y : number ) : Cylindrical

Sets the cylindrical components by copying the given values.

**radius**

The radius.

**theta**

The theta angle.

**y**

The height value.

**Returns:** A reference to this cylindrical.

<a id="setFromCartesianCoords"></a>

### .setFromCartesianCoords( x : number, y : number, z : number ) : Cylindrical

Sets the cylindrical components from the given Cartesian coordinates.

**x**

The x value.

**y**

The x value.

**z**

The x value.

**Returns:** A reference to this cylindrical.

<a id="setFromVector3"></a>

### .setFromVector3( v : Vector3 ) : Cylindrical

Sets the cylindrical components from the given vector which is assumed to hold Cartesian coordinates.

**v**

The vector to set.

**Returns:** A reference to this cylindrical.

<a id="Source"></a>

## Source

[src/math/Cylindrical.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Cylindrical.js)
