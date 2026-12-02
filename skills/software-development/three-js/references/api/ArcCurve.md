> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ArcCurve.html.md) · [API online](https://threejs.org/docs/pages/ArcCurve.html)

*Inheritance: Curve → EllipseCurve →*

<a id="ArcCurve"></a>

# ArcCurve

A curve representing an arc.

<a id="Constructor"></a>

## Constructor

### new ArcCurve( aX : number, aY : number, aRadius : number, aStartAngle : number, aEndAngle : number, aClockwise : boolean )

Constructs a new arc curve.

**aX**

The X center of the ellipse.

Default is `0`.

**aY**

The Y center of the ellipse.

Default is `0`.

**aRadius**

The radius of the ellipse in the x direction.

Default is `1`.

**aStartAngle**

The start angle of the curve in radians starting from the positive X axis.

Default is `0`.

**aEndAngle**

The end angle of the curve in radians starting from the positive X axis.

Default is `Math.PI*2`.

**aClockwise**

Whether the ellipse is drawn clockwise or not.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="isArcCurve"></a>

### .isArcCurve : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/extras/curves/ArcCurve.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/curves/ArcCurve.js)
