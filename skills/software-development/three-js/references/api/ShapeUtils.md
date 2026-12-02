> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShapeUtils.html.md) · [API online](https://threejs.org/docs/pages/ShapeUtils.html)

<a id="ShapeUtils"></a>

# ShapeUtils

A class containing utility functions for shapes.

## Static Methods

<a id="area"></a>

### .area( contour : Array.<Vector2> ) : number

Calculate area of a ( 2D ) contour polygon.

**contour**

An array of 2D points.

**Returns:** The area.

<a id="isClockWise"></a>

### .isClockWise( pts : Array.<Vector2> ) : boolean

Returns `true` if the given contour uses a clockwise winding order.

**pts**

An array of 2D points defining a polygon.

**Returns:** Whether the given contour uses a clockwise winding order or not.

<a id="triangulateShape"></a>

### .triangulateShape( contour : Array.<Vector2>, holes : Array.<Array.<Vector2>> ) : Array.<Array.<number>>

Triangulates the given shape definition.

**contour**

An array of 2D points defining the contour.

**holes**

An array that holds arrays of 2D points defining the holes.

**Returns:** An array that holds for each face definition an array with three indices.

<a id="Source"></a>

## Source

[src/extras/ShapeUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/ShapeUtils.js)
