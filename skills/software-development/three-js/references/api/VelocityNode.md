> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VelocityNode.html.md) · [API online](https://threejs.org/docs/pages/VelocityNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="VelocityNode"></a>

# VelocityNode

A node for representing motion or velocity vectors. Foundation for advanced post processing effects like motion blur or TRAA.

The node keeps track of the model, view and projection matrices of the previous frame and uses them to compute offsets in NDC space. These offsets represent the final velocity.

<a id="Constructor"></a>

## Constructor

### new VelocityNode()

Constructs a new vertex color node.

<a id="Properties"></a>

## Properties

<a id="currentProjectionMatrix"></a>

### .currentProjectionMatrix : UniformNode.<mat4>

The projection matrix of the current frame.

<a id="previousCameraViewMatrix"></a>

### .previousCameraViewMatrix : UniformNode.<mat4>

Uniform node representing the previous view matrix.

Default is `null`.

<a id="previousModelWorldMatrix"></a>

### .previousModelWorldMatrix : UniformNode.<mat4>

Uniform node representing the previous model matrix in world space.

Default is `null`.

<a id="previousProjectionMatrix"></a>

### .previousProjectionMatrix : UniformNode.<mat4>

Uniform node representing the previous projection matrix.

Default is `null`.

<a id="projectionMatrix"></a>

### .projectionMatrix : Matrix4

An optional projection matrix that overrides the camera's projection matrix.

Default is `null`.

<a id="updateAfterType"></a>

### .updateAfterType : string

Overwritten since velocity nodes save data after the update.

Default is `'object'`.

**Overrides:** [Node#updateAfterType](Node.md#updateAfterType)

<a id="updateType"></a>

### .updateType : string

Overwritten since velocity nodes are updated per object.

Default is `'object'`.

**Overrides:** [Node#updateType](Node.md#updateType)

<a id="Methods"></a>

## Methods

<a id="setProjectionMatrix"></a>

### .setProjectionMatrix( projectionMatrix : Matrix4 )

Sets the given projection matrix.

**projectionMatrix**

The projection matrix to set.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node.<vec2>

Implements the velocity computation based on the previous and current vertex data.

**builder**

A reference to the current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The motion vector.

<a id="update"></a>

### .update( frame : NodeFrame )

Updates velocity specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [Node#update](Node.md#update)

<a id="updateAfter"></a>

### .updateAfter( frame : NodeFrame )

Overwritten to updated velocity specific uniforms.

**frame**

A reference to the current node frame.

**Overrides:** [Node#updateAfter](Node.md#updateAfter)

<a id="Source"></a>

## Source

[src/nodes/accessors/VelocityNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/VelocityNode.js)
