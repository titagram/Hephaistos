> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/QuaternionKeyframeTrack.html.md) · [API online](https://threejs.org/docs/pages/QuaternionKeyframeTrack.html)

*Inheritance: KeyframeTrack →*

<a id="QuaternionKeyframeTrack"></a>

# QuaternionKeyframeTrack

A track for Quaternion keyframe values.

<a id="Constructor"></a>

## Constructor

### new QuaternionKeyframeTrack( name : string, times : Array.<number>, values : Array.<number>, interpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth )

Constructs a new Quaternion keyframe track.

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

<a id="ValueTypeName"></a>

### .ValueTypeName : string

The value type name.

Default is `'quaternion'`.

**Overrides:** [KeyframeTrack#ValueTypeName](KeyframeTrack.md#ValueTypeName)

<a id="Methods"></a>

## Methods

<a id="InterpolantFactoryMethodLinear"></a>

### .InterpolantFactoryMethodLinear( result : TypedArray ) : QuaternionLinearInterpolant

Overwritten so the method returns Quaternion based interpolant.

**result**

The result buffer.

**Overrides:** [KeyframeTrack#InterpolantFactoryMethodLinear](KeyframeTrack.md#InterpolantFactoryMethodLinear)

**Returns:** The new interpolant.

<a id="Source"></a>

## Source

[src/animation/tracks/QuaternionKeyframeTrack.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/tracks/QuaternionKeyframeTrack.js)
