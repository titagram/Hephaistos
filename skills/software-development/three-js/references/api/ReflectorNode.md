> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ReflectorNode.html.md) · [API online](https://threejs.org/docs/pages/ReflectorNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → TextureNode →*

<a id="ReflectorNode"></a>

# ReflectorNode

This node can be used to implement mirror-like flat reflective surfaces.

## Code Example

```js
const groundReflector = reflector();
material.colorNode = groundReflector;
const plane = new Mesh( geometry, material );
plane.add( groundReflector.target );
```

<a id="Constructor"></a>

## Constructor

### new ReflectorNode( parameters : Object )

Constructs a new reflector node.

**parameters**

An object holding configuration parameters.

Default is `{}`.

**target**

The 3D object the reflector is linked to.

Default is `new Object3D()`.

**resolutionScale**

The resolution scale.

Default is `1`.

**generateMipmaps**

Whether mipmaps should be generated or not.

Default is `false`.

**bounces**

Whether reflectors can render other reflector nodes or not.

Default is `true`.

**depth**

Whether depth data should be generated or not.

Default is `false`.

**samples**

Anti-Aliasing samples of the internal render-target.

**defaultTexture**

The default texture node.

**reflector**

The reflector base node.

<a id="Properties"></a>

## Properties

<a id="reflector"></a>

### .reflector : ReflectorBaseNode

A reference to the internal reflector node.

<a id="target"></a>

### .target : Object3D

A reference to 3D object the reflector is linked to.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. Should be called when the node is no longer in use.

**Overrides:** [TextureNode#dispose](https://threejs.org/docs/pages/TextureNode.html#dispose)

<a id="getDepthNode"></a>

### .getDepthNode() : Node

Returns a node representing the mirror's depth. That can be used to implement more advanced reflection effects like distance attenuation.

**Returns:** The depth node.

<a id="Source"></a>

## Source

[src/nodes/utils/ReflectorNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/ReflectorNode.js)
