> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SpotLightShadow.html.md) · [API online](https://threejs.org/docs/pages/SpotLightShadow.html)

*Inheritance: LightShadow →*

<a id="SpotLightShadow"></a>

# SpotLightShadow

Represents the shadow configuration of directional lights.

<a id="Constructor"></a>

## Constructor

### new SpotLightShadow()

Constructs a new spot light shadow.

<a id="Properties"></a>

## Properties

<a id="aspect"></a>

### .aspect : number

Texture aspect ratio.

Default is `1`.

<a id="focus"></a>

### .focus : number

Used to focus the shadow camera. The camera's field of view is set as a percentage of the spotlight's field-of-view. Range is `[0, 1]`.

Default is `1`.

<a id="isSpotLightShadow"></a>

### .isSpotLightShadow : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="toJSON"></a>

### .toJSON() : Object

Serializes the light shadow into JSON.

**Overrides:** [LightShadow#toJSON](LightShadow.md#toJSON)

See:

*   [ObjectLoader#parse](ObjectLoader.md#parse)

**Returns:** A JSON object representing the serialized light shadow.

<a id="Source"></a>

## Source

[src/lights/SpotLightShadow.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/SpotLightShadow.js)
