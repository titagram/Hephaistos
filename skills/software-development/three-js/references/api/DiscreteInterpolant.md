> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DiscreteInterpolant.html.md) · [API online](https://threejs.org/docs/pages/DiscreteInterpolant.html)

*Inheritance: Interpolant →*

<a id="DiscreteInterpolant"></a>

# DiscreteInterpolant

Interpolant that evaluates to the sample value at the position preceding the parameter.

<a id="Constructor"></a>

## Constructor

### new DiscreteInterpolant( parameterPositions : TypedArray, sampleValues : TypedArray, sampleSize : number, resultBuffer : TypedArray )

Constructs a new discrete interpolant.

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

[src/math/interpolants/DiscreteInterpolant.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/interpolants/DiscreteInterpolant.js)
