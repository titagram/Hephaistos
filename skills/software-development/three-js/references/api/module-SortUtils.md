> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-SortUtils.html.md) · [API online](https://threejs.org/docs/pages/module-SortUtils.html)

<a id="SortUtils"></a>

# SortUtils

<a id="Import"></a>

## Import

SortUtils is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as SortUtils from 'three/addons/utils/SortUtils.js';
```

## Static Methods

<a id="radixSort"></a>

### .radixSort( arr : Array.<Object>, opt : Object )

Hybrid radix sort from.

*   [https://gist.github.com/sciecode/93ed864dd77c5c8803c6a86698d68dab](https://gist.github.com/sciecode/93ed864dd77c5c8803c6a86698d68dab)
*   [https://github.com/mrdoob/three.js/pull/27202#issuecomment-1817640271](https://github.com/mrdoob/three.js/pull/27202#issuecomment-1817640271)

Expects unsigned 32b integer values.

**arr**

The array to sort.

**opt**

The options

<a id="Source"></a>

## Source

[examples/jsm/utils/SortUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/SortUtils.js)
