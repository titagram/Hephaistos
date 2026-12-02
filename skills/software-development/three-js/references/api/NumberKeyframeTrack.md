> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NumberKeyframeTrack.html.md) · [API online](https://threejs.org/docs/pages/NumberKeyframeTrack.html)

*Inheritance: KeyframeTrack →*

<a id="NumberKeyframeTrack"></a>

# NumberKeyframeTrack

A track for numeric keyframe values.

<a id="Constructor"></a>

## Constructor

### new NumberKeyframeTrack( name : string, times : Array.<number>, values : Array.<number>, interpolation : InterpolateLinear | InterpolateDiscrete | InterpolateSmooth )

Constructs a new number keyframe track.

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

Default is `'number'`.

**Overrides:** [KeyframeTrack#ValueTypeName](KeyframeTrack.md#ValueTypeName)

<a id="Source"></a>

## Source

[src/animation/tracks/NumberKeyframeTrack.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/tracks/NumberKeyframeTrack.js)
