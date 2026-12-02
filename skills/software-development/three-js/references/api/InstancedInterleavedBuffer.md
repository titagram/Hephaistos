> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InstancedInterleavedBuffer.html.md) · [API online](https://threejs.org/docs/pages/InstancedInterleavedBuffer.html)

*Inheritance: InterleavedBuffer →*

<a id="InstancedInterleavedBuffer"></a>

# InstancedInterleavedBuffer

An instanced version of an interleaved buffer.

<a id="Constructor"></a>

## Constructor

### new InstancedInterleavedBuffer( array : TypedArray, stride : number, meshPerAttribute : number )

Constructs a new instanced interleaved buffer.

**array**

A typed array with a shared buffer storing attribute data.

**stride**

The number of typed-array elements per vertex.

**meshPerAttribute**

Defines how often a value of this interleaved buffer should be repeated.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="isInstancedInterleavedBuffer"></a>

### .isInstancedInterleavedBuffer : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="meshPerAttribute"></a>

### .meshPerAttribute : number

Defines how often a value of this buffer attribute should be repeated, see [InstancedBufferAttribute#meshPerAttribute](InstancedBufferAttribute.md#meshPerAttribute).

Default is `1`.

<a id="Source"></a>

## Source

[src/core/InstancedInterleavedBuffer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/InstancedInterleavedBuffer.js)
