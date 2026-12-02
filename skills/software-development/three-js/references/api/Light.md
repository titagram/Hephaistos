> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Light.html.md) · [API online](https://threejs.org/docs/pages/Light.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Light"></a>

# Light

Abstract base class for lights - all other light types inherit the properties and methods described here.

<a id="Constructor"></a>

## Constructor

### new Light( color : number | Color | string, intensity : number ) (abstract)

Constructs a new light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

The light's color.

<a id="intensity"></a>

### .intensity : number

The light's intensity.

Default is `1`.

<a id="isLight"></a>

### .isLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

## Static Methods

<a id="registerNode"></a>

### .registerNode( lightNodeClass : AnalyticLightNode.constructor )

Registers the node class that `WebGPURenderer` uses to shade lights of this type.

**lightNodeClass**

The light node class.

<a id="Source"></a>

## Source

[src/lights/Light.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/Light.js)
