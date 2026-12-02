> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DataUtils.html.md) · [API online](https://threejs.org/docs/pages/DataUtils.html)

<a id="DataUtils"></a>

# DataUtils

A class containing utility functions for data.

## Static Methods

<a id="fromHalfFloat"></a>

### .fromHalfFloat( val : number ) : number

Returns a single precision floating point value (FP32) from the given half precision floating point value (FP16).

**val**

A half precision floating point value.

**Returns:** The FP32 value.

<a id="toHalfFloat"></a>

### .toHalfFloat( val : number ) : number

Returns a half precision floating point value (FP16) from the given single precision floating point value (FP32).

**val**

A single precision floating point value.

**Returns:** The FP16 value.

<a id="Source"></a>

## Source

[src/extras/DataUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/DataUtils.js)
