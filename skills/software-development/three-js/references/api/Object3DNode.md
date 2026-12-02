> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Object3DNode.html.md) · [API online](https://threejs.org/docs/pages/Object3DNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="Object3DNode"></a>

# Object3DNode

This node can be used to access transformation related metrics of 3D objects. Depending on the selected scope, a different metric is represented as a uniform in the shader. The following scopes are supported:

*   `POSITION`: The object's position in world space.
*   `VIEW_POSITION`: The object's position in view/camera space.
*   `DIRECTION`: The object's direction in world space.
*   `SCALE`: The object's scale in world space.
*   `WORLD_MATRIX`: The object's matrix in world space.

<a id="Constructor"></a>

## Constructor

### new Object3DNode( scope : 'position' | 'viewPosition' | 'direction' | 'scale' | 'worldMatrix', object3d : Object3D )

Constructs a new object 3D node.

**scope**

The node represents a different type of transformation depending on the scope.

**object3d**

The 3D object.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="object3d"></a>

### .object3d : Object3D

The 3D object.

Default is `null`.

<a id="scope"></a>

### .scope : 'position' | 'viewPosition' | 'direction' | 'scale' | 'worldMatrix'

The node reports a different type of transformation depending on the scope.

<a id="uniformNode"></a>

### .uniformNode : UniformNode

Holds the value of the node as a uniform.

<a id="updateType"></a>

### .updateType : string

Overwritten since this type of node is updated per object.

Default is `'object'`.

**Overrides:** [Node#updateType](Node.md#updateType)

<a id="Methods"></a>

## Methods

<a id="generate"></a>

### .generate( builder : NodeBuilder ) : string

Generates the code snippet of the uniform node. The node type of the uniform node also depends on the selected scope.

**builder**

The current node builder.

**Overrides:** [Node#generate](Node.md#generate)

**Returns:** The generated code snippet.

<a id="generateNodeType"></a>

### .generateNodeType() : 'mat4' | 'vec3' | 'float'

Overwritten since the node type is inferred from the scope.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="update"></a>

### .update( frame : NodeFrame )

Updates the uniform value depending on the scope.

**frame**

The current node frame.

**Overrides:** [Node#update](Node.md#update)

<a id="Source"></a>

## Source

[src/nodes/accessors/Object3DNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/Object3DNode.js)
