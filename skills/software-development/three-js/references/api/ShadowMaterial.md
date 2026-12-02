> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowMaterial.html.md) · [API online](https://threejs.org/docs/pages/ShadowMaterial.html)

*Inheritance: EventDispatcher → Material →*

<a id="ShadowMaterial"></a>

# ShadowMaterial

This material can receive shadows, but otherwise is completely transparent.

## Code Example

```js
const geometry = new THREE.PlaneGeometry( 2000, 2000 );
geometry.rotateX( - Math.PI / 2 );
const material = new THREE.ShadowMaterial();
material.opacity = 0.2;
const plane = new THREE.Mesh( geometry, material );
plane.position.y = -200;
plane.receiveShadow = true;
scene.add( plane );
```

<a id="Constructor"></a>

## Constructor

### new ShadowMaterial( parameters : Object )

Constructs a new shadow material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

Color of the material.

Default is `(0,0,0)`.

<a id="fog"></a>

### .fog : boolean

Whether the material is affected by fog or not.

Default is `true`.

<a id="isShadowMaterial"></a>

### .isShadowMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="transparent"></a>

### .transparent : boolean

Overwritten since shadow materials are transparent by default.

Default is `true`.

**Overrides:** [Material#transparent](Material.md#transparent)

<a id="Source"></a>

## Source

[src/materials/ShadowMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/ShadowMaterial.js)
