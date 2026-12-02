> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Vector4.html.md) · [API online](https://threejs.org/docs/pages/Vector4.html)

<a id="Vector4"></a>

# Vector4

Class representing a 4D vector. A 4D vector is an ordered quadruplet of numbers (labeled x, y, z and w), which can be used to represent a number of things, such as:

*   A point in 4D space.
*   A direction and length in 4D space. In three.js the length will always be the Euclidean distance(straight-line distance) from `(0, 0, 0, 0)` to `(x, y, z, w)` and the direction is also measured from `(0, 0, 0, 0)` towards `(x, y, z, w)`.
*   Any arbitrary ordered quadruplet of numbers.

There are other things a 4D vector can be used to represent, however these are the most common uses in _three.js_.

Iterating through a vector instance will yield its components `(x, y, z, w)` in the corresponding order.

## Code Example

```js
const a = new THREE.Vector4( 0, 1, 0, 0 );
//no arguments; will be initialised to (0, 0, 0, 1)
const b = new THREE.Vector4( );
const d = a.dot( b );
```

<a id="Constructor"></a>

## Constructor

### new Vector4( x : number, y : number, z : number, w : number )

Constructs a new 4D vector.

**x**

The x value of this vector.

Default is `0`.

**y**

The y value of this vector.

Default is `0`.

**z**

The z value of this vector.

Default is `0`.

**w**

The w value of this vector.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="height"></a>

### .height : number

Alias for [Vector4#w](#w).

<a id="w"></a>

### .w : number

The w value of this vector.

<a id="width"></a>

### .width : number

Alias for [Vector4#z](#z).

<a id="x"></a>

### .x : number

The x value of this vector.

<a id="y"></a>

### .y : number

The y value of this vector.

<a id="z"></a>

### .z : number

The z value of this vector.

<a id="Methods"></a>

## Methods

<a id="add"></a>

### .add( v : Vector4 ) : Vector4

Adds the given vector to this instance.

**v**

The vector to add.

**Returns:** A reference to this vector.

<a id="addScalar"></a>

### .addScalar( s : number ) : Vector4

Adds the given scalar value to all components of this instance.

**s**

The scalar to add.

**Returns:** A reference to this vector.

<a id="addScaledVector"></a>

### .addScaledVector( v : Vector4, s : number ) : Vector4

Adds the given vector scaled by the given factor to this instance.

**v**

The vector.

**s**

The factor that scales `v`.

**Returns:** A reference to this vector.

<a id="addVectors"></a>

### .addVectors( a : Vector4, b : Vector4 ) : Vector4

Adds the given vectors and stores the result in this instance.

**a**

The first vector.

**b**

The second vector.

**Returns:** A reference to this vector.

<a id="applyMatrix4"></a>

### .applyMatrix4( m : Matrix4 ) : Vector4

Multiplies this vector with the given 4x4 matrix.

**m**

The 4x4 matrix.

**Returns:** A reference to this vector.

<a id="ceil"></a>

### .ceil() : Vector4

The components of this vector are rounded up to the nearest integer value.

**Returns:** A reference to this vector.

<a id="clamp"></a>

### .clamp( min : Vector4, max : Vector4 ) : Vector4

If this vector's x, y, z or w value is greater than the max vector's x, y, z or w value, it is replaced by the corresponding value. If this vector's x, y, z or w value is less than the min vector's x, y, z or w value, it is replaced by the corresponding value.

**min**

The minimum x, y and z values.

**max**

The maximum x, y and z values in the desired range.

**Returns:** A reference to this vector.

<a id="clampLength"></a>

### .clampLength( min : number, max : number ) : Vector4

If this vector's length is greater than the max value, it is replaced by the max value. If this vector's length is less than the min value, it is replaced by the min value.

**min**

The minimum value the vector length will be clamped to.

**max**

The maximum value the vector length will be clamped to.

**Returns:** A reference to this vector.

<a id="clampScalar"></a>

### .clampScalar( minVal : number, maxVal : number ) : Vector4

If this vector's x, y, z or w values are greater than the max value, they are replaced by the max value. If this vector's x, y, z or w values are less than the min value, they are replaced by the min value.

**minVal**

The minimum value the components will be clamped to.

**maxVal**

The maximum value the components will be clamped to.

**Returns:** A reference to this vector.

<a id="clone"></a>

### .clone() : Vector4

Returns a new vector with copied values from this instance.

**Returns:** A clone of this instance.

<a id="copy"></a>

### .copy( v : Vector3 | Vector4 ) : Vector4

Copies the values of the given vector to this instance.

**v**

The vector to copy.

**Returns:** A reference to this vector.

<a id="divide"></a>

### .divide( v : Vector4 ) : Vector4

Divides this instance by the given vector.

**v**

The vector to divide.

**Returns:** A reference to this vector.

<a id="divideScalar"></a>

### .divideScalar( scalar : number ) : Vector4

Divides this vector by the given scalar.

**scalar**

The scalar to divide.

**Returns:** A reference to this vector.

<a id="dot"></a>

### .dot( v : Vector4 ) : number

Calculates the dot product of the given vector with this instance.

**v**

The vector to compute the dot product with.

**Returns:** The result of the dot product.

<a id="equals"></a>

### .equals( v : Vector4 ) : boolean

Returns `true` if this vector is equal with the given one.

**v**

The vector to test for equality.

**Returns:** Whether this vector is equal with the given one.

<a id="floor"></a>

### .floor() : Vector4

The components of this vector are rounded down to the nearest integer value.

**Returns:** A reference to this vector.

<a id="fromArray"></a>

### .fromArray( array : Array.<number>, offset : number ) : Vector4

Sets this vector's x value to be `array[ offset ]`, y value to be `array[ offset + 1 ]`, z value to be `array[ offset + 2 ]`, w value to be `array[ offset + 3 ]`.

**array**

An array holding the vector component values.

**offset**

The offset into the array.

Default is `0`.

**Returns:** A reference to this vector.

<a id="fromBufferAttribute"></a>

### .fromBufferAttribute( attribute : BufferAttribute, index : number ) : Vector4

Sets the components of this vector from the given buffer attribute.

**attribute**

The buffer attribute holding vector data.

**index**

The index into the attribute.

**Returns:** A reference to this vector.

<a id="getComponent"></a>

### .getComponent( index : number ) : number

Returns the value of the vector component which matches the given index.

**index**

The component index. `0` equals to x, `1` equals to y, `2` equals to z, `3` equals to w.

**Returns:** A vector component value.

<a id="length"></a>

### .length() : number

Computes the Euclidean length (straight-line length) from (0, 0, 0, 0) to (x, y, z, w).

**Returns:** The length of this vector.

<a id="lengthSq"></a>

### .lengthSq() : number

Computes the square of the Euclidean length (straight-line length) from (0, 0, 0, 0) to (x, y, z, w). If you are comparing the lengths of vectors, you should compare the length squared instead as it is slightly more efficient to calculate.

**Returns:** The square length of this vector.

<a id="lerp"></a>

### .lerp( v : Vector4, alpha : number ) : Vector4

Linearly interpolates between the given vector and this instance, where alpha is the percent distance along the line - alpha = 0 will be this vector, and alpha = 1 will be the given one.

**v**

The vector to interpolate towards.

**alpha**

The interpolation factor, typically in the closed interval `[0, 1]`.

**Returns:** A reference to this vector.

<a id="lerpVectors"></a>

### .lerpVectors( v1 : Vector4, v2 : Vector4, alpha : number ) : Vector4

Linearly interpolates between the given vectors, where alpha is the percent distance along the line - alpha = 0 will be first vector, and alpha = 1 will be the second one. The result is stored in this instance.

**v1**

The first vector.

**v2**

The second vector.

**alpha**

The interpolation factor, typically in the closed interval `[0, 1]`.

**Returns:** A reference to this vector.

<a id="manhattanLength"></a>

### .manhattanLength() : number

Computes the Manhattan length of this vector.

**Returns:** The length of this vector.

<a id="max"></a>

### .max( v : Vector4 ) : Vector4

If this vector's x, y, z or w value is less than the given vector's x, y, z or w value, replace that value with the corresponding max value.

**v**

The vector.

**Returns:** A reference to this vector.

<a id="min"></a>

### .min( v : Vector4 ) : Vector4

If this vector's x, y, z or w value is greater than the given vector's x, y, z or w value, replace that value with the corresponding min value.

**v**

The vector.

**Returns:** A reference to this vector.

<a id="multiply"></a>

### .multiply( v : Vector4 ) : Vector4

Multiplies the given vector with this instance.

**v**

The vector to multiply.

**Returns:** A reference to this vector.

<a id="multiplyScalar"></a>

### .multiplyScalar( scalar : number ) : Vector4

Multiplies the given scalar value with all components of this instance.

**scalar**

The scalar to multiply.

**Returns:** A reference to this vector.

<a id="negate"></a>

### .negate() : Vector4

Inverts this vector - i.e. sets x = -x, y = -y, z = -z, w = -w.

**Returns:** A reference to this vector.

<a id="normalize"></a>

### .normalize() : Vector4

Converts this vector to a unit vector - that is, sets it equal to a vector with the same direction as this one, but with a vector length of `1`.

**Returns:** A reference to this vector.

<a id="random"></a>

### .random() : Vector4

Sets each component of this vector to a pseudo-random value between `0` and `1`, excluding `1`.

**Returns:** A reference to this vector.

<a id="round"></a>

### .round() : Vector4

The components of this vector are rounded to the nearest integer value

**Returns:** A reference to this vector.

<a id="roundToZero"></a>

### .roundToZero() : Vector4

The components of this vector are rounded towards zero (up if negative, down if positive) to an integer value.

**Returns:** A reference to this vector.

<a id="set"></a>

### .set( x : number, y : number, z : number, w : number ) : Vector4

Sets the vector components.

**x**

The value of the x component.

**y**

The value of the y component.

**z**

The value of the z component.

**w**

The value of the w component.

**Returns:** A reference to this vector.

<a id="setAxisAngleFromQuaternion"></a>

### .setAxisAngleFromQuaternion( q : Quaternion ) : Vector4

Sets the x, y and z components of this vector to the quaternion's axis and w to the angle.

**q**

The Quaternion to set.

**Returns:** A reference to this vector.

<a id="setAxisAngleFromRotationMatrix"></a>

### .setAxisAngleFromRotationMatrix( m : Matrix4 ) : Vector4

Sets the x, y and z components of this vector to the axis of rotation and w to the angle.

**m**

A 4x4 matrix of which the upper left 3x3 matrix is a pure rotation matrix.

**Returns:** A reference to this vector.

<a id="setComponent"></a>

### .setComponent( index : number, value : number ) : Vector4

Allows to set a vector component with an index.

**index**

The component index. `0` equals to x, `1` equals to y, `2` equals to z, `3` equals to w.

**value**

The value to set.

**Returns:** A reference to this vector.

<a id="setFromMatrixPosition"></a>

### .setFromMatrixPosition( m : Matrix4 ) : Vector4

Sets the vector components to the position elements of the given transformation matrix.

**m**

The 4x4 matrix.

**Returns:** A reference to this vector.

<a id="setLength"></a>

### .setLength( length : number ) : Vector4

Sets this vector to a vector with the same direction as this one, but with the specified length.

**length**

The new length of this vector.

**Returns:** A reference to this vector.

<a id="setScalar"></a>

### .setScalar( scalar : number ) : Vector4

Sets the vector components to the same value.

**scalar**

The value to set for all vector components.

**Returns:** A reference to this vector.

<a id="setW"></a>

### .setW( w : number ) : Vector4

Sets the vector's w component to the given value

**w**

The value to set.

**Returns:** A reference to this vector.

<a id="setX"></a>

### .setX( x : number ) : Vector4

Sets the vector's x component to the given value

**x**

The value to set.

**Returns:** A reference to this vector.

<a id="setY"></a>

### .setY( y : number ) : Vector4

Sets the vector's y component to the given value

**y**

The value to set.

**Returns:** A reference to this vector.

<a id="setZ"></a>

### .setZ( z : number ) : Vector4

Sets the vector's z component to the given value

**z**

The value to set.

**Returns:** A reference to this vector.

<a id="sub"></a>

### .sub( v : Vector4 ) : Vector4

Subtracts the given vector from this instance.

**v**

The vector to subtract.

**Returns:** A reference to this vector.

<a id="subScalar"></a>

### .subScalar( s : number ) : Vector4

Subtracts the given scalar value from all components of this instance.

**s**

The scalar to subtract.

**Returns:** A reference to this vector.

<a id="subVectors"></a>

### .subVectors( a : Vector4, b : Vector4 ) : Vector4

Subtracts the given vectors and stores the result in this instance.

**a**

The first vector.

**b**

The second vector.

**Returns:** A reference to this vector.

<a id="toArray"></a>

### .toArray( array : Array.<number>, offset : number ) : Array.<number>

Writes the components of this vector to the given array. If no array is provided, the method returns a new instance.

**array**

The target array holding the vector components.

Default is `[]`.

**offset**

Index of the first element in the array.

Default is `0`.

**Returns:** The vector components.

<a id="Source"></a>

## Source

[src/math/Vector4.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Vector4.js)
