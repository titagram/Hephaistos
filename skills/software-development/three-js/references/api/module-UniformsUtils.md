> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-UniformsUtils.html.md) · [API online](https://threejs.org/docs/pages/module-UniformsUtils.html)

<a id="UniformsUtils"></a>

# UniformsUtils

Provides utility functions for managing uniforms.

## Static Methods

<a id="cloneUniforms"></a>

### .cloneUniforms( src : Object ) : Object

Clones the given uniform definitions by performing a deep-copy. That means if the value of a uniform refers to an object like a Vector3 or Texture, the cloned uniform will refer to a new object reference.

**src**

An object representing uniform definitions.

**Returns:** The cloned uniforms.

<a id="mergeUniforms"></a>

### .mergeUniforms( uniforms : Array ) : Object

Merges the given uniform definitions into a single object. Since the method internally uses cloneUniforms(), it performs a deep-copy when producing the merged uniform definitions.

**uniforms**

An array of objects containing uniform definitions.

**Returns:** The merged uniforms.

<a id="Source"></a>

## Source

[src/renderers/shaders/UniformsUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/shaders/UniformsUtils.js)
