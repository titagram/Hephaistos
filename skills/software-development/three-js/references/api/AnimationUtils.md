> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationUtils.html.md) · [API online](https://threejs.org/docs/pages/AnimationUtils.html)

<a id="AnimationUtils"></a>

# AnimationUtils

A class with various methods to assist with animations.

## Static Methods

<a id="convertArray"></a>

### .convertArray( array : TypedArray | Array, type : TypedArray.constructor ) : TypedArray

Converts an array to a specific type

**array**

The array to convert.

**type**

The constructor of a type array.

**Returns:** The converted array

<a id="flattenJSON"></a>

### .flattenJSON( jsonKeys : Array.<number>, times : Array.<number>, values : Array.<number>, valuePropertyName : string )

Used for parsing AOS keyframe formats.

**jsonKeys**

A list of JSON keyframes.

**times**

This array will be filled with keyframe times by this method.

**values**

This array will be filled with keyframe values by this method.

**valuePropertyName**

The name of the property to use.

<a id="getKeyframeOrder"></a>

### .getKeyframeOrder( times : Array.<number> ) : Array.<number>

Returns an array by which times and values can be sorted.

**times**

The keyframe time values.

**Returns:** The array.

<a id="hasTangents"></a>

### .hasTangents( settings : Object ) : boolean

Returns `true` if the given keyframe track settings hold Bezier tangent data.

**settings**

The settings of a keyframe track.

**Returns:** Whether both tangent arrays are defined or not.

<a id="isTypedArray"></a>

### .isTypedArray( object : any ) : boolean

Returns `true` if the given object is a typed array.

**object**

The object to check.

**Returns:** Whether the given object is a typed array.

<a id="makeClipAdditive"></a>

### .makeClipAdditive( targetClip : AnimationClip, referenceFrame : number, referenceClip : AnimationClip, fps : number ) : AnimationClip

Converts the keyframes of the given animation clip to an additive format.

**targetClip**

The clip to make additive.

**referenceFrame**

The reference frame.

Default is `0`.

**referenceClip**

The reference clip.

Default is `targetClip`.

**fps**

The FPS.

Default is `30`.

**Returns:** The updated clip which is now additive.

<a id="sortedArray"></a>

### .sortedArray( values : Array.<number>, stride : number, order : Array.<number> ) : Array.<number>

Sorts the given array by the previously computed order via `getKeyframeOrder()`.

**values**

The values to sort.

**stride**

The stride.

**order**

The sort order.

**Returns:** The sorted values.

<a id="subclip"></a>

### .subclip( sourceClip : AnimationClip, name : string, startFrame : number, endFrame : number, fps : number ) : AnimationClip

Creates a new clip, containing only the segment of the original clip between the given frames.

**sourceClip**

The values to sort.

**name**

The name of the clip.

**startFrame**

The start frame.

**endFrame**

The end frame.

**fps**

The FPS.

Default is `30`.

**Returns:** The new sub clip.

<a id="Source"></a>

## Source

[src/animation/AnimationUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/AnimationUtils.js)
