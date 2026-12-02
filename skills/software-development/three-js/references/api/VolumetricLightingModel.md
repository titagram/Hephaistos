> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VolumetricLightingModel.html.md) · [API online](https://threejs.org/docs/pages/VolumetricLightingModel.html)

*Inheritance: LightingModel →*

<a id="VolumetricLightingModel"></a>

# VolumetricLightingModel

VolumetricLightingModel class extends the LightingModel to implement volumetric lighting effects. This model calculates the scattering and transmittance of light through a volumetric medium. It dynamically adjusts the direction of the ray based on the camera and object positions. The model supports custom scattering and depth nodes to enhance the lighting effects.

<a id="Constructor"></a>

## Constructor

### new VolumetricLightingModel()

<a id="Source"></a>

## Source

[src/nodes/functions/VolumetricLightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/VolumetricLightingModel.js)
