> Three.js r187 · Addons / Modifiers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TessellateModifier.html.md) · [API online](https://threejs.org/docs/pages/TessellateModifier.html)

<a id="TessellateModifier"></a>

# TessellateModifier

This class can be used to modify a geometry by breaking its edges if they are longer than maximum length.

## Code Example

```js
const modifier = new TessellateModifier( 8, 6 );
geometry = modifier.modify( geometry );
```

<a id="Import"></a>

## Import

TessellateModifier is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TessellateModifier } from 'three/addons/modifiers/TessellateModifier.js';
```

<a id="Constructor"></a>

## Constructor

### new TessellateModifier( maxEdgeLength : number, maxIterations : number )

Constructs a new Tessellate modifier.

**maxEdgeLength**

The maximum edge length.

Default is `0.1`.

**maxIterations**

The number of iterations.

Default is `6`.

<a id="Properties"></a>

## Properties

<a id="maxEdgeLength"></a>

### .maxEdgeLength : number

The maximum edge length.

Default is `0.1`.

<a id="maxIterations"></a>

### .maxIterations : number

The maximum edge length.

Default is `0.1`.

<a id="Methods"></a>

## Methods

<a id="modify"></a>

### .modify( geometry : BufferGeometry ) : BufferGeometry

Returns a new, modified version of the given geometry by applying a tessellation. Please note that the resulting geometry is always non-indexed.

**geometry**

The geometry to modify.

**Returns:** A new, modified geometry.

<a id="Source"></a>

## Source

[examples/jsm/modifiers/TessellateModifier.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/modifiers/TessellateModifier.js)
