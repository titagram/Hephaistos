> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Bone.html.md) · [API online](https://threejs.org/docs/pages/Bone.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Bone"></a>

# Bone

A bone which is part of a [Skeleton](Skeleton.md). The skeleton in turn is used by the [SkinnedMesh](SkinnedMesh.md).

## Code Example

```js
const root = new THREE.Bone();
const child = new THREE.Bone();
root.add( child );
child.position.y = 5;
```

<a id="Constructor"></a>

## Constructor

### new Bone()

Constructs a new bone.

<a id="Properties"></a>

## Properties

<a id="isBone"></a>

### .isBone : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/objects/Bone.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Bone.js)
