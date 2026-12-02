> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StringKeyframeTrack.html.md) · [API online](https://threejs.org/docs/pages/StringKeyframeTrack.html)

*Inheritance: KeyframeTrack →*

<a id="StringKeyframeTrack"></a>

# StringKeyframeTrack

A track for string keyframe values.

<a id="Constructor"></a>

## Constructor

### new StringKeyframeTrack( name : string, times : Array.<number>, values : Array.<string> )

Constructs a new string keyframe track.

This keyframe track type has no `interpolation` parameter because the interpolation is always discrete.

**name**

The keyframe track's name.

**times**

A list of keyframe times.

**values**

A list of keyframe values.

<a id="Properties"></a>

## Properties

<a id="DefaultInterpolation"></a>

### .DefaultInterpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth

The default interpolation type of this keyframe track.

Default is `InterpolateDiscrete`.

**Overrides:** [KeyframeTrack#DefaultInterpolation](KeyframeTrack.md#DefaultInterpolation)

<a id="ValueBufferType"></a>

### .ValueBufferType : TypedArray | Array

The value buffer type of this keyframe track.

Default is `Array.constructor`.

**Overrides:** [KeyframeTrack#ValueBufferType](KeyframeTrack.md#ValueBufferType)

<a id="ValueTypeName"></a>

### .ValueTypeName : string

The value type name.

Default is `'string'`.

**Overrides:** [KeyframeTrack#ValueTypeName](KeyframeTrack.md#ValueTypeName)

<a id="Source"></a>

## Source

[src/animation/tracks/StringKeyframeTrack.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/tracks/StringKeyframeTrack.js)
