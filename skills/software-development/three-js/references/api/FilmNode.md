> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FilmNode.html.md) · [API online](https://threejs.org/docs/pages/FilmNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="FilmNode"></a>

# FilmNode

Post processing node for creating a film grain effect.

<a id="Import"></a>

## Import

FilmNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { film } from 'three/addons/tsl/display/FilmNode.js';
```

<a id="Constructor"></a>

## Constructor

### new FilmNode( inputNode : Node, intensityNode : Node.<float>, uvNode : Node.<vec2> )

Constructs a new film node.

**inputNode**

The node that represents the input of the effect.

**intensityNode**

A node that represents the effect's intensity.

Default is `null`.

**uvNode**

A node that allows to pass custom (e.g. animated) uv data.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="inputNode"></a>

### .inputNode : Node

The node that represents the input of the effect.

<a id="intensityNode"></a>

### .intensityNode : Node.<float>

A node that represents the effect's intensity.

Default is `null`.

<a id="uvNode"></a>

### .uvNode : Node.<vec2>

A node that allows to pass custom (e.g. animated) uv data.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : ShaderCallNodeInternal

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/FilmNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/FilmNode.js)
