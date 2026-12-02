> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubicInterpolant.html.md) · [API online](https://threejs.org/docs/pages/CubicInterpolant.html)

*Inheritance: Interpolant →*

<a id="CubicInterpolant"></a>

# CubicInterpolant

Fast and simple cubic spline interpolant.

It was derived from a Hermitian construction setting the first derivative at each sample position to the linear slope between neighboring positions over their parameter interval.

<a id="Constructor"></a>

## Constructor

### new CubicInterpolant( parameterPositions : TypedArray, sampleValues : TypedArray, sampleSize : number, resultBuffer : TypedArray )

Constructs a new cubic interpolant.

**parameterPositions**

The parameter positions hold the interpolation factors.

**sampleValues**

The sample values.

**sampleSize**

The sample size

**resultBuffer**

The result buffer.

<a id="Source"></a>

## Source

[src/math/interpolants/CubicInterpolant.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/interpolants/CubicInterpolant.js)
