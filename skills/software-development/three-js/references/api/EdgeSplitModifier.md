> Three.js r187 · Addons / Modifiers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EdgeSplitModifier.html.md) · [API online](https://threejs.org/docs/pages/EdgeSplitModifier.html)

<a id="EdgeSplitModifier"></a>

# EdgeSplitModifier

The modifier can be used to split faces at sharp edges. This allows to compute normals without smoothing the edges which can lead to an improved visual result.

## Code Example

```js
const modifier = new EdgeSplitModifier();
geometry = modifier.modify( geometry, Math.PI * 0.4 );
```

<a id="Import"></a>

## Import

EdgeSplitModifier is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { EdgeSplitModifier } from 'three/addons/modifiers/EdgeSplitModifier.js';
```

<a id="Constructor"></a>

## Constructor

### new EdgeSplitModifier()

<a id="Methods"></a>

## Methods

<a id="modify"></a>

### .modify( geometry : BufferGeometry, cutOffAngle : number, tryKeepNormals : boolean ) : BufferGeometry

Returns a new, modified version of the given geometry by applying an edge-split operation. Please note that the resulting geometry is always indexed.

**geometry**

The geometry to modify.

**cutOffAngle**

The cut off angle in radians.

**tryKeepNormals**

Whether to try to keep normals or not.

Default is `true`.

**Returns:** A new, modified geometry.

<a id="Source"></a>

## Source

[examples/jsm/modifiers/EdgeSplitModifier.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/modifiers/EdgeSplitModifier.js)
