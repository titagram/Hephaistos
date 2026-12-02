> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LensflareElement.html.md) · [API online](https://threejs.org/docs/pages/LensflareElement.html)

<a id="LensflareElement"></a>

# LensflareElement

Represents a single flare that can be added to a [Lensflare](Lensflare.md) container.

<a id="Import"></a>

## Import

LensflareElement is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LensflareElement } from 'three/addons/objects/Lensflare.js';
```

<a id="Constructor"></a>

## Constructor

### new LensflareElement( texture : Texture, size : number, distance : number, color : Color )

Constructs a new lensflare element.

**texture**

The flare's texture.

**size**

The size in pixels.

Default is `1`.

**distance**

The normalized distance (`[0,1]`) from the light source. A value of `0` means the flare is located at light source.

Default is `0`.

**color**

The flare's color

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

The flare's color

Default is `(1,1,1)`.

<a id="distance"></a>

### .distance : number

The normalized distance (`[0,1]`) from the light source. A value of `0` means the flare is located at light source.

Default is `0`.

<a id="size"></a>

### .size : number

The size in pixels.

Default is `1`.

<a id="texture"></a>

### .texture : Texture

The flare's texture.

<a id="Source"></a>

## Source

[examples/jsm/objects/Lensflare.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/Lensflare.js)
