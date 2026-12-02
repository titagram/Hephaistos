> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IESSpotLight.html.md) · [API online](https://threejs.org/docs/pages/IESSpotLight.html)

*Inheritance: EventDispatcher → Object3D → Light → SpotLight →*

<a id="IESSpotLight"></a>

# IESSpotLight

A IES version of [SpotLight](SpotLight.md). Can only be used with [WebGPURenderer](WebGPURenderer.md).

<a id="Constructor"></a>

## Constructor

### new IESSpotLight( color : number | Color | string, intensity : number, distance : number, angle : number, penumbra : number, decay : number )

Constructs a new IES spot light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity measured in candela (cd).

Default is `1`.

**distance**

Maximum range of the light. `0` means no limit.

Default is `0`.

**angle**

Maximum angle of light dispersion from its direction whose upper bound is `Math.PI/2`.

Default is `Math.PI/3`.

**penumbra**

Percent of the spotlight cone that is attenuated due to penumbra. Value range is `[0,1]`.

Default is `0`.

**decay**

The amount the light dims along the distance of the light.

Default is `2`.

<a id="Properties"></a>

## Properties

<a id="iesMap"></a>

### .iesMap : Texture

The IES map. It's a lookup table that stores normalized attenuation factors (0.0 to 1.0) that represent the light's intensity at a specific angle.

Default is `null`.

<a id="Source"></a>

## Source

[src/lights/webgpu/IESSpotLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/webgpu/IESSpotLight.js)
