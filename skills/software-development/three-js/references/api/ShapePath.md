> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShapePath.html.md) · [API online](https://threejs.org/docs/pages/ShapePath.html)

<a id="ShapePath"></a>

# ShapePath

This class is used to convert a series of paths to an array of shapes. It is specifically used in context of fonts and SVG.

<a id="Constructor"></a>

## Constructor

### new ShapePath()

Constructs a new shape path.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

The color of the shape.

<a id="currentPath"></a>

### .currentPath : Path

The current path that is being generated.

Default is `null`.

<a id="subPaths"></a>

### .subPaths : Array.<Path>

The paths that have been generated for this shape.

Default is `[]`.

<a id="userData"></a>

### .userData : Object

An object that can be used to store custom data about the shape path. Mainly used by SVGLoader to store style information.

<a id="Methods"></a>

## Methods

<a id="bezierCurveTo"></a>

### .bezierCurveTo( aCP1x : number, aCP1y : number, aCP2x : number, aCP2y : number, aX : number, aY : number ) : ShapePath

Adds an instance of [CubicBezierCurve](CubicBezierCurve.md) to the path by connecting the current point with the given one.

**aCP1x**

The x coordinate of the first control point.

**aCP1y**

The y coordinate of the first control point.

**aCP2x**

The x coordinate of the second control point.

**aCP2y**

The y coordinate of the second control point.

**aX**

The x coordinate of the end point.

**aY**

The y coordinate of the end point.

**Returns:** A reference to this shape path.

<a id="lineTo"></a>

### .lineTo( x : number, y : number ) : ShapePath

Adds an instance of [LineCurve](LineCurve.md) to the path by connecting the current point with the given one.

**x**

The x coordinate of the end point.

**y**

The y coordinate of the end point.

**Returns:** A reference to this shape path.

<a id="moveTo"></a>

### .moveTo( x : number, y : number ) : ShapePath

Creates a new path and moves it current point to the given one.

**x**

The x coordinate.

**y**

The y coordinate.

**Returns:** A reference to this shape path.

<a id="quadraticCurveTo"></a>

### .quadraticCurveTo( aCPx : number, aCPy : number, aX : number, aY : number ) : ShapePath

Adds an instance of [QuadraticBezierCurve](QuadraticBezierCurve.md) to the path by connecting the current point with the given one.

**aCPx**

The x coordinate of the control point.

**aCPy**

The y coordinate of the control point.

**aX**

The x coordinate of the end point.

**aY**

The y coordinate of the end point.

**Returns:** A reference to this shape path.

<a id="splineThru"></a>

### .splineThru( pts : Array.<Vector2> ) : ShapePath

Adds an instance of [SplineCurve](SplineCurve.md) to the path by connecting the current point with the given list of points.

**pts**

An array of points in 2D space.

**Returns:** A reference to this shape path.

<a id="toShapes"></a>

### .toShapes() : Array.<Shape>

Converts the paths into an array of shapes.

**Returns:** An array of shapes.

<a id="Source"></a>

## Source

[src/extras/core/ShapePath.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/core/ShapePath.js)
