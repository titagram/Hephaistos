> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Line3.html.md) · [API online](https://threejs.org/docs/pages/Line3.html)

<a id="Line3"></a>

# Line3

An analytical line segment in 3D space represented by a start and end point.

<a id="Constructor"></a>

## Constructor

### new Line3( start : Vector3, end : Vector3 )

Constructs a new line segment.

**start**

Start of the line segment.

Default is `(0,0,0)`.

**end**

End of the line segment.

Default is `(0,0,0)`.

<a id="Properties"></a>

## Properties

<a id="end"></a>

### .end : Vector3

End of the line segment.

<a id="start"></a>

### .start : Vector3

Start of the line segment.

<a id="Methods"></a>

## Methods

<a id="applyMatrix4"></a>

### .applyMatrix4( matrix : Matrix4 ) : Line3

Applies a 4x4 transformation matrix to this line segment.

**matrix**

The transformation matrix.

**Returns:** A reference to this line segment.

<a id="at"></a>

### .at( t : number, target : Vector3 ) : Vector3

Returns a vector at a certain position along the line segment.

**t**

A value between `[0,1]` to represent a position along the line segment.

**target**

The target vector that is used to store the method's result.

**Returns:** The point along the line segment.

<a id="clone"></a>

### .clone() : Line3

Returns a new line segment with copied values from this instance.

**Returns:** A clone of this instance.

<a id="closestPointToPoint"></a>

### .closestPointToPoint( point : Vector3, clampToLine : boolean, target : Vector3 ) : Vector3

Returns the closest point on the line for a given point.

**point**

The point to compute the closest point on the line for.

**clampToLine**

Whether to clamp the result to the range `[0,1]` or not.

**target**

The target vector that is used to store the method's result.

**Returns:** The closest point on the line.

<a id="closestPointToPointParameter"></a>

### .closestPointToPointParameter( point : Vector3, clampToLine : boolean ) : number

Returns a point parameter based on the closest point as projected on the line segment.

**point**

The point for which to return a point parameter.

**clampToLine**

Whether to clamp the result to the range `[0,1]` or not.

**Returns:** The point parameter.

<a id="copy"></a>

### .copy( line : Line3 ) : Line3

Copies the values of the given line segment to this instance.

**line**

The line segment to copy.

**Returns:** A reference to this line segment.

<a id="delta"></a>

### .delta( target : Vector3 ) : Vector3

Returns the delta vector of the line segment's start and end point.

**target**

The target vector that is used to store the method's result.

**Returns:** The delta vector.

<a id="distance"></a>

### .distance() : number

Returns the Euclidean distance between the line' start and end point.

**Returns:** The Euclidean distance.

<a id="distanceSq"></a>

### .distanceSq() : number

Returns the squared Euclidean distance between the line' start and end point.

**Returns:** The squared Euclidean distance.

<a id="distanceSqToLine3"></a>

### .distanceSqToLine3( line : Line3, c1 : Vector3, c2 : Vector3 ) : number

Returns the closest squared distance between this line segment and the given one.

**line**

The line segment to compute the closest squared distance to.

**c1**

The closest point on this line segment.

**c2**

The closest point on the given line segment.

**Returns:** The squared distance between this line segment and the given one.

<a id="equals"></a>

### .equals( line : Line3 ) : boolean

Returns `true` if this line segment is equal with the given one.

**line**

The line segment to test for equality.

**Returns:** Whether this line segment is equal with the given one.

<a id="getCenter"></a>

### .getCenter( target : Vector3 ) : Vector3

Returns the center of the line segment.

**target**

The target vector that is used to store the method's result.

**Returns:** The center point.

<a id="set"></a>

### .set( start : Vector3, end : Vector3 ) : Line3

Sets the start and end values by copying the given vectors.

**start**

The start point.

**end**

The end point.

**Returns:** A reference to this line segment.

<a id="Source"></a>

## Source

[src/math/Line3.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Line3.js)
