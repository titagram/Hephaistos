> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UniformsGroup.html.md) · [API online](https://threejs.org/docs/pages/UniformsGroup.html)

*Inheritance: EventDispatcher →*

<a id="UniformsGroup"></a>

# UniformsGroup

A class for managing multiple uniforms in a single group. The renderer will process such a definition as a single UBO.

Since this class can only be used in context of [ShaderMaterial](ShaderMaterial.md), it is only supported in [WebGLRenderer](WebGLRenderer.md).

<a id="Constructor"></a>

## Constructor

### new UniformsGroup()

Constructs a new uniforms group.

<a id="Properties"></a>

## Properties

<a id="buffer"></a>

### .buffer : Float32Array

A Float32 array buffer with the uniform values.

**Overrides:** [UniformBuffer#buffer](https://threejs.org/docs/pages/UniformBuffer.html#buffer)

<a id="byteLength"></a>

### .byteLength : number

The byte length of the buffer with correct buffer alignment.

**Overrides:** [UniformBuffer#byteLength](https://threejs.org/docs/pages/UniformBuffer.html#byteLength)

<a id="id"></a>

### .id : number (readonly)

The ID of the 3D object.

<a id="isUniformsGroup"></a>

### .isUniformsGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

### .isUniformsGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the uniforms group.

**Overrides:** [UniformBuffer#name](https://threejs.org/docs/pages/UniformBuffer.html#name)

<a id="uniforms"></a>

### .uniforms : Array.<Uniform>

An array holding the uniforms.

### .uniforms : Array.<Uniform>

An array of uniform objects.

The order of uniforms in this array must match the order of uniforms in the shader.

<a id="usage"></a>

### .usage : StaticDrawUsage | DynamicDrawUsage | StreamDrawUsage | StaticReadUsage | DynamicReadUsage | StreamReadUsage | StaticCopyUsage | DynamicCopyUsage | StreamCopyUsage

The buffer usage.

Default is `StaticDrawUsage`.

<a id="values"></a>

### .values : Array.<number>

An array with the raw uniform values.

<a id="Methods"></a>

## Methods

<a id="add"></a>

### .add( uniform : Uniform ) : UniformsGroup

Adds the given uniform to this uniforms group.

**uniform**

The uniform to add.

**Returns:** A reference to this uniforms group.

<a id="addUniform"></a>

### .addUniform( uniform : Uniform ) : UniformsGroup

Adds a uniform to this group.

**uniform**

The uniform to add.

**Returns:** A reference to this group.

<a id="addUniformUpdateRange"></a>

### .addUniformUpdateRange( uniform : Uniform )

Adds a uniform's update range to this buffer.

**uniform**

The uniform.

<a id="clearUpdateRanges"></a>

### .clearUpdateRanges()

Clears all update ranges of this buffer.

**Overrides:** [UniformBuffer#clearUpdateRanges](https://threejs.org/docs/pages/UniformBuffer.html#clearUpdateRanges)

<a id="clone"></a>

### .clone() : UniformsGroup

Returns a new uniforms group with copied values from this instance.

**Overrides:** [UniformBuffer#clone](https://threejs.org/docs/pages/UniformBuffer.html#clone)

**Returns:** A clone of this instance.

### .clone() : UniformsGroup

Returns a clone of this uniforms group. The clone has its own buffer and update state.

**Overrides:** [UniformBuffer#clone](https://threejs.org/docs/pages/UniformBuffer.html#clone)

**Returns:** The cloned uniforms group.

<a id="copy"></a>

### .copy( source : UniformsGroup ) : UniformsGroup

Copies the values of the given uniforms group to this instance.

**source**

The uniforms group to copy.

**Returns:** A reference to this uniforms group.

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

<a id="Fires"></a>

##### Fires:

*   [Texture#event:dispose](https://threejs.org/docs/pages/Texture.html#event:dispose)

### .release()

Releases the buffer.

**Overrides:** [UniformBuffer#release](https://threejs.org/docs/pages/UniformBuffer.html#release)

<a id="remove"></a>

### .remove( uniform : Uniform ) : UniformsGroup

Removes the given uniform from this uniforms group.

**uniform**

The uniform to remove.

**Returns:** A reference to this uniforms group.

<a id="removeUniform"></a>

### .removeUniform( uniform : Uniform ) : UniformsGroup

Removes a uniform from this group.

**uniform**

The uniform to remove.

**Returns:** A reference to this group.

<a id="setName"></a>

### .setName( name : string ) : UniformsGroup

Sets the name of this uniforms group.

**name**

The name to set.

**Returns:** A reference to this uniforms group.

<a id="setUsage"></a>

### .setUsage( value : StaticDrawUsage | DynamicDrawUsage | StreamDrawUsage | StaticReadUsage | DynamicReadUsage | StreamReadUsage | StaticCopyUsage | DynamicCopyUsage | StreamCopyUsage ) : UniformsGroup

Sets the usage of this uniforms group.

**value**

The usage to set.

**Returns:** A reference to this uniforms group.

<a id="update"></a>

### .update() : boolean

Updates this group by updating each uniform object of the internal uniform list. The uniform objects check if their values has actually changed so this method only returns `true` if there is a real value change.

**Overrides:** [UniformBuffer#update](https://threejs.org/docs/pages/UniformBuffer.html#update)

**Returns:** Whether the uniforms have been updated and must be uploaded to the GPU.

<a id="updateByType"></a>

### .updateByType( uniform : Uniform ) : boolean

Updates a given uniform by calling an update method matching the uniforms type.

**uniform**

The uniform to update.

**Returns:** Whether the uniform has been updated or not.

<a id="updateColor"></a>

### .updateColor( uniform : ColorUniform ) : boolean

Updates a given Color uniform.

**uniform**

The Color uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateMatrix3"></a>

### .updateMatrix3( uniform : Matrix3Uniform ) : boolean

Updates a given Matrix3 uniform.

**uniform**

The Matrix3 uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateMatrix4"></a>

### .updateMatrix4( uniform : Matrix4Uniform ) : boolean

Updates a given Matrix4 uniform.

**uniform**

The Matrix4 uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateNumber"></a>

### .updateNumber( uniform : NumberUniform ) : boolean

Updates a given Number uniform.

**uniform**

The Number uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateVector2"></a>

### .updateVector2( uniform : Vector2Uniform ) : boolean

Updates a given Vector2 uniform.

**uniform**

The Vector2 uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateVector3"></a>

### .updateVector3( uniform : Vector3Uniform ) : boolean

Updates a given Vector3 uniform.

**uniform**

The Vector3 uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="updateVector4"></a>

### .updateVector4( uniform : Vector4Uniform ) : boolean

Updates a given Vector4 uniform.

**uniform**

The Vector4 uniform.

**Returns:** Whether the uniform has been updated or not.

<a id="Source"></a>

## Source

[src/core/UniformsGroup.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/UniformsGroup.js)
