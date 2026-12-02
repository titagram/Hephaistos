> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Interpolant.html.md) · [API online](https://threejs.org/docs/pages/Interpolant.html)

<a id="Interpolant"></a>

# Interpolant

Abstract base class of interpolants over parametric samples.

The parameter domain is one dimensional, typically the time or a path along a curve defined by the data.

The sample values can have any dimensionality and derived classes may apply special interpretations to the data.

This class provides the interval seek in a Template Method, deferring the actual interpolation to derived classes.

Time complexity is O(1) for linear access crossing at most two points and O(log N) for random access, where N is the number of positions.

References: [http://www.oodesign.com/template-method-pattern.html](http://www.oodesign.com/template-method-pattern.html)

<a id="Constructor"></a>

## Constructor

### new Interpolant( parameterPositions : TypedArray, sampleValues : TypedArray, sampleSize : number, resultBuffer : TypedArray ) (abstract)

Constructs a new interpolant.

**parameterPositions**

The parameter positions hold the interpolation factors.

**sampleValues**

The sample values.

**sampleSize**

The sample size

**resultBuffer**

The result buffer.

<a id="Properties"></a>

## Properties

<a id="DefaultSettings_"></a>

### .DefaultSettings_ : Object

The default settings object.

<a id="parameterPositions"></a>

### .parameterPositions : TypedArray

The parameter positions.

<a id="resultBuffer"></a>

### .resultBuffer : TypedArray

The result buffer.

<a id="sampleValues"></a>

### .sampleValues : TypedArray

The sample values.

<a id="settings"></a>

### .settings : Object

The interpolation settings.

Default is `null`.

<a id="valueSize"></a>

### .valueSize : TypedArray

The value size.

<a id="Methods"></a>

## Methods

<a id="copySampleValue_"></a>

### .copySampleValue_( index : number ) : TypedArray

Copies a sample value to the result buffer.

**index**

An index into the sample value buffer.

**Returns:** The result buffer.

<a id="evaluate"></a>

### .evaluate( t : number ) : TypedArray

Evaluate the interpolant at position `t`.

**t**

The interpolation factor.

**Returns:** The result buffer.

<a id="getSettings_"></a>

### .getSettings_() : Object

Returns the interpolation settings.

**Returns:** The interpolation settings.

<a id="interpolate_"></a>

### .interpolate_( i1 : number, t0 : number, t : number, t1 : number ) : TypedArray (abstract)

Copies a sample value to the result buffer.

**i1**

An index into the sample value buffer.

**t0**

The previous interpolation factor.

**t**

The current interpolation factor.

**t1**

The next interpolation factor.

**Returns:** The result buffer.

<a id="intervalChanged_"></a>

### .intervalChanged_( i1 : number, t0 : number, t1 : number )

Optional method that is executed when the interval has changed.

**i1**

An index into the sample value buffer.

**t0**

The previous interpolation factor.

**t1**

The next interpolation factor.

<a id="Source"></a>

## Source

[src/math/Interpolant.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Interpolant.js)
