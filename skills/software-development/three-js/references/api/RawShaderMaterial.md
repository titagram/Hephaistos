> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RawShaderMaterial.html.md) · [API online](https://threejs.org/docs/pages/RawShaderMaterial.html)

*Inheritance: EventDispatcher → Material → ShaderMaterial →*

<a id="RawShaderMaterial"></a>

# RawShaderMaterial

This class works just like [ShaderMaterial](ShaderMaterial.md), except that definitions of built-in uniforms and attributes are not automatically prepended to the GLSL shader code.

`RawShaderMaterial` can only be used with [WebGLRenderer](WebGLRenderer.md).

<a id="Constructor"></a>

## Constructor

### new RawShaderMaterial( parameters : Object )

Constructs a new raw shader material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="isRawShaderMaterial"></a>

### .isRawShaderMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/materials/RawShaderMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/RawShaderMaterial.js)
