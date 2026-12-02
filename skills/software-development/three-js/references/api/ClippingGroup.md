> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ClippingGroup.html.md) · [API online](https://threejs.org/docs/pages/ClippingGroup.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="ClippingGroup"></a>

# ClippingGroup

In earlier three.js versions, clipping was defined globally on the renderer or on material level. This special version of `THREE.Group` allows to encode the clipping state into the scene graph. Meaning if you create an instance of this group, all descendant 3D objects will be affected by the respective clipping planes.

Note: `ClippingGroup` can only be used with `WebGPURenderer`.

<a id="Constructor"></a>

## Constructor

### new ClippingGroup()

Constructs a new clipping group.

<a id="Properties"></a>

## Properties

<a id="clipIntersection"></a>

### .clipIntersection : boolean

Whether the intersection of the clipping planes is used to clip objects, rather than their union.

Default is `false`.

<a id="clipShadows"></a>

### .clipShadows : boolean

Whether shadows should be clipped or not.

Default is `false`.

<a id="clippingPlanes"></a>

### .clippingPlanes : Array.<Plane>

An array with clipping planes.

<a id="enabled"></a>

### .enabled : boolean

Whether clipping should be enabled or not.

Default is `true`.

<a id="isClippingGroup"></a>

### .isClippingGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/objects/ClippingGroup.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/ClippingGroup.js)
