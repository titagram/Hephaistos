> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Group.html.md) · [API online](https://threejs.org/docs/pages/Group.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Group"></a>

# Group

This is almost identical to an [Object3D](Object3D.md). Its purpose is to make working with groups of objects syntactically clearer.

## Code Example

```js
// Create a group and add the two cubes.
// These cubes can now be rotated / scaled etc as a group.
const group = new THREE.Group();
group.add( meshA );
group.add( meshB );
scene.add( group );
```

<a id="Constructor"></a>

## Constructor

### new Group()

<a id="Properties"></a>

## Properties

<a id="isGroup"></a>

### .isGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/objects/Group.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Group.js)
