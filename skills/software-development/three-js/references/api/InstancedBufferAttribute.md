> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InstancedBufferAttribute.html.md) · [API online](https://threejs.org/docs/pages/InstancedBufferAttribute.html)

*Inheritance: BufferAttribute →*

<a id="InstancedBufferAttribute"></a>

# InstancedBufferAttribute

An instanced version of a buffer attribute.

<a id="Constructor"></a>

## Constructor

### new InstancedBufferAttribute( array : TypedArray, itemSize : number, normalized : boolean, meshPerAttribute : number )

Constructs a new instanced buffer attribute.

**array**

The array holding the attribute data.

**itemSize**

The item size.

**normalized**

Whether the data are normalized or not.

Default is `false`.

**meshPerAttribute**

How often a value of this buffer attribute should be repeated.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="isInstancedBufferAttribute"></a>

### .isInstancedBufferAttribute : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="meshPerAttribute"></a>

### .meshPerAttribute : number

Defines how often a value of this buffer attribute should be repeated. A value of one means that each value of the instanced attribute is used for a single instance. A value of two means that each value is used for two consecutive instances (and so on).

Default is `1`.

<a id="Source"></a>

## Source

[src/core/InstancedBufferAttribute.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/InstancedBufferAttribute.js)
