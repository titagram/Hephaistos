> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Uniform.html.md) · [API online](https://threejs.org/docs/pages/Uniform.html)

<a id="Uniform"></a>

# Uniform

Represents a uniform which is a global shader variable. They are passed to shader programs.

When declaring a uniform of a [ShaderMaterial](ShaderMaterial.md), it is declared by value or by object.

Since this class can only be used in context of [ShaderMaterial](ShaderMaterial.md), it is only supported in [WebGLRenderer](WebGLRenderer.md).

## Code Example

```js
uniforms: {
	time: { value: 1.0 },
	resolution: new Uniform( new Vector2() )
};
```

<a id="Constructor"></a>

## Constructor

### new Uniform( value : any )

Constructs a new uniform.

**value**

The uniform value.

<a id="Properties"></a>

## Properties

<a id="boundary"></a>

### .boundary : number

Used to build the uniform buffer according to the STD140 layout. Derived uniforms will set this property to a data type specific value.

<a id="index"></a>

### .index : number

This property is set by [UniformsGroup](UniformsGroup.md) and marks the index position in the uniform array.

<a id="itemSize"></a>

### .itemSize : number

The item size. Derived uniforms will set this property to a data type specific value.

<a id="name"></a>

### .name : string

The uniform's name.

<a id="offset"></a>

### .offset : number

This property is set by [UniformsGroup](UniformsGroup.md) and marks the start position in the uniform buffer.

<a id="value"></a>

### .value : any

The uniform value.

### .value : any

The uniform's value.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : Uniform

Returns a new uniform with copied values from this instance. If the value has a `clone()` method, the value is cloned as well.

**Returns:** A clone of this instance.

<a id="getValue"></a>

### .getValue() : any

Returns the uniform's value.

**Returns:** The value.

<a id="setValue"></a>

### .setValue( value : any )

Sets the uniform's value.

**value**

The value to set.

<a id="Source"></a>

## Source

[src/core/Uniform.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/Uniform.js)
