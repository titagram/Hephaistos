> Three.js r187 · Addons / Webxr · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-Text2D.html.md) · [API online](https://threejs.org/docs/pages/module-Text2D.html)

<a id="Text2D"></a>

# Text2D

<a id="Import"></a>

## Import

Text2D is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import * as Text2D from 'three/addons/webxr/Text2D.js';
```

<a id="Methods"></a>

## Methods

<a id="createText"></a>

### .createText( message : string, height : number ) : Mesh (inner)

A helper function for creating a simple plane mesh that can be used as a text label. The mesh's material holds a canvas texture that displays the given message.

**message**

The message to display.

**height**

The labels height.

**Returns:** The plane mesh representing a text label.

<a id="Source"></a>

## Source

[examples/jsm/webxr/Text2D.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/Text2D.js)
