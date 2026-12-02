> Three.js r187 · Addons / Gpgpu · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CountingSort.html.md) · [API online](https://threejs.org/docs/pages/CountingSort.html)

<a id="CountingSort"></a>

# CountingSort

A reusable GPU counting sort.

This computes a stable-ish permutation of the integers `[0, count)` that orders them by an arbitrary, user supplied `uint` key ("bin") in the range `[0, binCount)`. It is a good fit for approximate ordering of large element counts (hundreds of thousands to millions) where an exact comparison sort such as a bitonic sort (see [BitonicSort](https://threejs.org/docs/pages/BitonicSort.html)) would be too slow: a counting sort only requires a fixed number of passes (reset, histogram, prefix sum, scatter) regardless of `count`, at the cost of only being accurate to the resolution of `binCount` - elements that land in the same bin end up in an unspecified relative order.

This class does not compute the sort key itself. Instead, a TSL function is supplied via [CountingSort#setBinNode](#setBinNode) that maps the current `instanceIndex` to a bin, and an equivalent plain JavaScript function can be supplied to [CountingSort#computeCPU](#computeCPU) for platforms without compute shader support (e.g. the WebGL backend of [WebGPURenderer](WebGPURenderer.md)).

## Code Example

```js
const sort = new CountingSort( count, { binCount: 4096 } );
sort.setBinNode( () => {
	// return a `Node<uint>` bin index for `instanceIndex`, e.g. derived from a depth value.
} );
sort.compute( renderer );
// `sort.orderRead` now holds a storage buffer of `count` indices, ordered by bin.
```

<a id="Import"></a>

## Import

CountingSort is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CountingSort } from 'three/addons/gpgpu/CountingSort.js';
```

<a id="Constructor"></a>

## Constructor

### new CountingSort( count : number, options : Object )

Constructs a new counting sort.

**count**

The number of elements to sort.

**options**

Options that modify the counting sort.

Default is `{}`.

**binCount**

The number of bins/buckets the sort key is quantized into. Larger values improve sort accuracy at the cost of a longer (but still single-pass) prefix sum.

Default is `4096`.

**workgroupSize**

The workgroup size of the compute shaders executed during the sort.

Default is `256`.

<a id="Properties"></a>

## Properties

<a id="binCount"></a>

### .binCount : number

The number of bins/buckets the sort key is quantized into.

<a id="binRead"></a>

### .binRead : StorageBufferNode

A read-only storage node holding each element's bin, computed during the histogram pass.

<a id="binWrite"></a>

### .binWrite : StorageBufferNode

A writable storage node holding each element's bin.

<a id="count"></a>

### .count : number

The number of elements to sort.

<a id="histogramAtomic"></a>

### .histogramAtomic : StorageBufferNode

An atomic storage node used to accumulate the per-bin histogram.

<a id="offsetAtomic"></a>

### .offsetAtomic : StorageBufferNode

An atomic storage node used both for the exclusive prefix sum of the histogram and, during the scatter pass, as a per-bin write cursor.

<a id="orderAttribute"></a>

### .orderAttribute : StorageBufferAttribute

The buffer attribute holding the sorted order (a permutation of `[0, count)`). This is also the attribute that is kept up to date by [CountingSort#computeCPU](#computeCPU).

<a id="orderRead"></a>

### .orderRead : StorageBufferNode

A read-only storage node for the sorted order buffer.

<a id="orderWrite"></a>

### .orderWrite : StorageBufferNode

A writable storage node for the sorted order buffer.

<a id="workgroupSize"></a>

### .workgroupSize : number

The workgroup size of the compute shaders executed during the sort.

<a id="Methods"></a>

## Methods

<a id="compute"></a>

### .compute( renderer : Renderer )

Executes a complete counting sort on the GPU, updating [CountingSort#orderRead](#orderRead).

**renderer**

The current scene's renderer.

<a id="computeCPU"></a>

### .computeCPU( binFn : function )

Executes a complete counting sort on the CPU, updating [CountingSort#orderAttribute](#orderAttribute). Intended as a fallback for backends without compute shader support.

**binFn**

A function taking an element index and returning its bin (a plain number in `[0, binCount)`).

<a id="enableWebGLBuffers"></a>

### .enableWebGLBuffers()

Enables the WebGL-specific storage buffer path (PBO + dynamic draw usage) for the order buffer. Only needed when [CountingSort#computeCPU](#computeCPU) is used with the WebGL backend of [WebGPURenderer](WebGPURenderer.md).

<a id="setBinNode"></a>

### .setBinNode( binNode : function )

Sets the TSL function used to compute the bin of the element currently referenced by `instanceIndex`, and (re)builds the compute nodes used by [CountingSort#compute](#compute).

**binNode**

A parameterless function returning a `Node<uint>` in `[0, binCount)`.

<a id="Source"></a>

## Source

[examples/jsm/gpgpu/CountingSort.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/gpgpu/CountingSort.js)
