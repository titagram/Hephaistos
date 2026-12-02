> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Float16BufferAttribute.html.md) · [API online](https://threejs.org/docs/pages/Float16BufferAttribute.html)

*Inheritance: BufferAttribute →*

<a id="Float16BufferAttribute"></a>

# Float16BufferAttribute

Convenient class that can be used when creating a `Float16` buffer attribute with a plain `Array` instance.

This class automatically converts to and from FP16 via `Uint16Array` since `Float16Array` browser support is still problematic.

<a id="Constructor"></a>

## Constructor

### new Float16BufferAttribute( array : Array.<number> | Uint16Array, itemSize : number, normalized : boolean )

Constructs a new buffer attribute.

**array**

The array holding the attribute data.

**itemSize**

The item size.

**normalized**

Whether the data are normalized or not.

Default is `false`.

<a id="Source"></a>

## Source

[src/core/BufferAttribute.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/BufferAttribute.js)
