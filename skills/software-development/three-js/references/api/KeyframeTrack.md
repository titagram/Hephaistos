> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/KeyframeTrack.html.md) · [API online](https://threejs.org/docs/pages/KeyframeTrack.html)

<a id="KeyframeTrack"></a>

# KeyframeTrack

Represents a timed sequence of keyframes, which are composed of lists of times and related values, and which are used to animate a specific property of an object.

<a id="Constructor"></a>

## Constructor

### new KeyframeTrack( name : string, times : Array.<number>, values : Array.<(number|string|boolean)>, interpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth | InterpolateBezier )

Constructs a new keyframe track.

**name**

The keyframe track's name.

**times**

A list of keyframe times.

**values**

A list of keyframe values.

**interpolation**

The interpolation type.

<a id="Properties"></a>

## Properties

<a id="DefaultInterpolation"></a>

### .DefaultInterpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth | InterpolateBezier

The default interpolation type of this keyframe track.

Default is `InterpolateLinear`.

<a id="TimeBufferType"></a>

### .TimeBufferType : TypedArray | Array

The time buffer type of this keyframe track.

Default is `Float32Array.constructor`.

<a id="ValueBufferType"></a>

### .ValueBufferType : TypedArray | Array

The value buffer type of this keyframe track.

Default is `Float32Array.constructor`.

<a id="ValueTypeName"></a>

### .ValueTypeName : string

The value type name.

Default is `''`.

<a id="name"></a>

### .name : string

The track's name can refer to morph targets or bones or possibly other values within an animated object. See PropertyBinding#parseTrackName for the forms of strings that can be parsed for property binding.

<a id="times"></a>

### .times : Float32Array

The keyframe times.

<a id="values"></a>

### .values : Float32Array

The keyframe values.

<a id="Methods"></a>

## Methods

<a id="InterpolantFactoryMethodBezier"></a>

### .InterpolantFactoryMethodBezier( result : TypedArray ) : BezierInterpolant

Factory method for creating a new Bezier interpolant.

The Bezier interpolant requires tangent data to be set via the `settings` property on the track before creating the interpolant. The settings should contain:

*   `inTangents`: Float32Array with \[time, value\] pairs per keyframe per component
*   `outTangents`: Float32Array with \[time, value\] pairs per keyframe per component

**result**

The result buffer.

**Returns:** The new interpolant.

<a id="InterpolantFactoryMethodDiscrete"></a>

### .InterpolantFactoryMethodDiscrete( result : TypedArray ) : DiscreteInterpolant

Factory method for creating a new discrete interpolant.

**result**

The result buffer.

**Returns:** The new interpolant.

<a id="InterpolantFactoryMethodLinear"></a>

### .InterpolantFactoryMethodLinear( result : TypedArray ) : LinearInterpolant

Factory method for creating a new linear interpolant.

**result**

The result buffer.

**Returns:** The new interpolant.

<a id="InterpolantFactoryMethodSmooth"></a>

### .InterpolantFactoryMethodSmooth( result : TypedArray ) : CubicInterpolant

Factory method for creating a new smooth interpolant.

**result**

The result buffer.

**Returns:** The new interpolant.

<a id="clone"></a>

### .clone() : KeyframeTrack

Returns a new keyframe track with copied values from this instance.

**Returns:** A clone of this instance.

<a id="getInterpolation"></a>

### .getInterpolation() : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth | InterpolateBezier

Returns the current interpolation type.

**Returns:** The interpolation type.

<a id="getValueSize"></a>

### .getValueSize() : number

Returns the value size.

**Returns:** The value size.

<a id="optimize"></a>

### .optimize() : KeyframeTrack

Optimizes this keyframe track by removing equivalent sequential keys (which are common in morph target sequences).

**Returns:** A reference to this keyframe track.

<a id="scale"></a>

### .scale( timeScale : number ) : KeyframeTrack

Scale all keyframe times by a factor (useful for frame - seconds conversions).

**timeScale**

The time scale.

**Returns:** A reference to this keyframe track.

<a id="setInterpolation"></a>

### .setInterpolation( interpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth | InterpolateBezier ) : KeyframeTrack

Defines the interpolation factor method for this keyframe track.

**interpolation**

The interpolation type.

**Returns:** A reference to this keyframe track.

<a id="shift"></a>

### .shift( timeOffset : number ) : KeyframeTrack

Moves all keyframes either forward or backward in time.

**timeOffset**

The offset to move the time values.

**Returns:** A reference to this keyframe track.

<a id="trim"></a>

### .trim( startTime : number, endTime : number ) : KeyframeTrack

Removes keyframes before and after animation without changing any values within the defined time range.

Note: The method does not shift around keys to the start of the track time, because for interpolated keys this will change their values

**startTime**

The start time.

**endTime**

The end time.

**Returns:** A reference to this keyframe track.

<a id="validate"></a>

### .validate() : boolean

Performs minimal validation on the keyframe track. Returns `true` if the values are valid.

**Returns:** Whether the keyframes are valid or not.

## Static Methods

<a id="toJSON"></a>

### .toJSON( track : KeyframeTrack ) : Object

Converts the keyframe track to JSON.

**track**

The keyframe track to serialize.

**Returns:** The serialized keyframe track as JSON.

<a id="Source"></a>

## Source

[src/animation/KeyframeTrack.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/KeyframeTrack.js)
