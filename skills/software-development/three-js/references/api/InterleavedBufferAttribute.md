> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InterleavedBufferAttribute.html.md) · [API online](https://threejs.org/docs/pages/InterleavedBufferAttribute.html)

<a id="InterleavedBufferAttribute"></a>

# InterleavedBufferAttribute

An alternative version of a buffer attribute with interleaved data. Interleaved attributes share a common interleaved data storage ([InterleavedBuffer](InterleavedBuffer.md)) and refer with different offsets into the buffer.

<a id="Constructor"></a>

## Constructor

### new InterleavedBufferAttribute( interleavedBuffer : InterleavedBuffer, itemSize : number, offset : number, normalized : boolean )

Constructs a new interleaved buffer attribute.

**interleavedBuffer**

The buffer holding the interleaved data.

**itemSize**

The item size.

**offset**

The attribute offset into the buffer.

**normalized**

Whether the data are normalized or not.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="array"></a>

### .array : TypedArray

The array holding the interleaved buffer attribute data.

<a id="count"></a>

### .count : number (readonly)

The item count of this buffer attribute.

<a id="data"></a>

### .data : InterleavedBuffer

The buffer holding the interleaved data.

<a id="isInterleavedBufferAttribute"></a>

### .isInterleavedBufferAttribute : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="itemSize"></a>

### .itemSize : number

The item size, see [BufferAttribute#itemSize](BufferAttribute.md#itemSize).

<a id="name"></a>

### .name : string

The name of the buffer attribute.

<a id="needsUpdate"></a>

### .needsUpdate : number

Flag to indicate that this attribute has changed and should be re-sent to the GPU. Set this to `true` when you modify the value of the array.

Default is `false`.

<a id="normalized"></a>

### .normalized : InterleavedBuffer

Whether the data are normalized or not, see [BufferAttribute#normalized](BufferAttribute.md#normalized)

<a id="offset"></a>

### .offset : number

The attribute offset into the buffer.

<a id="Methods"></a>

## Methods

<a id="applyMatrix4"></a>

### .applyMatrix4( m : Matrix4 ) : InterleavedBufferAttribute

Applies the given 4x4 matrix to the given attribute. Only works with item size `3`.

**m**

The matrix to apply.

**Returns:** A reference to this instance.

<a id="applyNormalMatrix"></a>

### .applyNormalMatrix( m : Matrix3 ) : InterleavedBufferAttribute

Applies the given 3x3 normal matrix to the given attribute. Only works with item size `3`.

**m**

The normal matrix to apply.

**Returns:** A reference to this instance.

<a id="clone"></a>

### .clone( data : Object ) : BufferAttribute | InterleavedBufferAttribute

Returns a new buffer attribute with copied values from this instance.

If no parameter is provided, cloning an interleaved buffer attribute will de-interleave buffer data.

**data**

An object with interleaved buffers that allows to retain the interleaved property.

**Returns:** A clone of this instance.

<a id="getComponent"></a>

### .getComponent( index : number, component : number ) : number

Returns the given component of the vector at the given index.

**index**

The index into the buffer attribute.

**component**

The component index.

**Returns:** The returned value.

<a id="getW"></a>

### .getW( index : number ) : number

Returns the w component of the vector at the given index.

**index**

The index into the buffer attribute.

**Returns:** The w component.

<a id="getX"></a>

### .getX( index : number ) : number

Returns the x component of the vector at the given index.

**index**

The index into the buffer attribute.

**Returns:** The x component.

<a id="getY"></a>

### .getY( index : number ) : number

Returns the y component of the vector at the given index.

**index**

The index into the buffer attribute.

**Returns:** The y component.

<a id="getZ"></a>

### .getZ( index : number ) : number

Returns the z component of the vector at the given index.

**index**

The index into the buffer attribute.

**Returns:** The z component.

<a id="setComponent"></a>

### .setComponent( index : number, component : number, value : number ) : InterleavedBufferAttribute

Sets the given value to the given component of the vector at the given index.

**index**

The index into the buffer attribute.

**component**

The component index.

**value**

The value to set.

**Returns:** A reference to this instance.

<a id="setW"></a>

### .setW( index : number, w : number ) : InterleavedBufferAttribute

Sets the w component of the vector at the given index.

**index**

The index into the buffer attribute.

**w**

The value to set.

**Returns:** A reference to this instance.

<a id="setX"></a>

### .setX( index : number, x : number ) : InterleavedBufferAttribute

Sets the x component of the vector at the given index.

**index**

The index into the buffer attribute.

**x**

The value to set.

**Returns:** A reference to this instance.

<a id="setXY"></a>

### .setXY( index : number, x : number, y : number ) : InterleavedBufferAttribute

Sets the x and y component of the vector at the given index.

**index**

The index into the buffer attribute.

**x**

The value for the x component to set.

**y**

The value for the y component to set.

**Returns:** A reference to this instance.

<a id="setXYZ"></a>

### .setXYZ( index : number, x : number, y : number, z : number ) : InterleavedBufferAttribute

Sets the x, y and z component of the vector at the given index.

**index**

The index into the buffer attribute.

**x**

The value for the x component to set.

**y**

The value for the y component to set.

**z**

The value for the z component to set.

**Returns:** A reference to this instance.

<a id="setXYZW"></a>

### .setXYZW( index : number, x : number, y : number, z : number, w : number ) : InterleavedBufferAttribute

Sets the x, y, z and w component of the vector at the given index.

**index**

The index into the buffer attribute.

**x**

The value for the x component to set.

**y**

The value for the y component to set.

**z**

The value for the z component to set.

**w**

The value for the w component to set.

**Returns:** A reference to this instance.

<a id="setY"></a>

### .setY( index : number, y : number ) : InterleavedBufferAttribute

Sets the y component of the vector at the given index.

**index**

The index into the buffer attribute.

**y**

The value to set.

**Returns:** A reference to this instance.

<a id="setZ"></a>

### .setZ( index : number, z : number ) : InterleavedBufferAttribute

Sets the z component of the vector at the given index.

**index**

The index into the buffer attribute.

**z**

The value to set.

**Returns:** A reference to this instance.

<a id="toJSON"></a>

### .toJSON( data : Object ) : Object

Serializes the buffer attribute into JSON.

If no parameter is provided, cloning an interleaved buffer attribute will de-interleave buffer data.

**data**

An optional value holding meta information about the serialization.

**Returns:** A JSON object representing the serialized buffer attribute.

<a id="transformDirection"></a>

### .transformDirection( m : Matrix4 ) : InterleavedBufferAttribute

Applies the given 4x4 matrix to the given attribute. Only works with item size `3` and with direction vectors.

**m**

The matrix to apply.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/core/InterleavedBufferAttribute.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/InterleavedBufferAttribute.js)
