> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineDashedMaterial.html.md) · [API online](https://threejs.org/docs/pages/LineDashedMaterial.html)

*Inheritance: EventDispatcher → Material → LineBasicMaterial →*

<a id="LineDashedMaterial"></a>

# LineDashedMaterial

A material for rendering line primitives.

Materials define the appearance of renderable 3D objects.

## Code Example

```js
const material = new THREE.LineDashedMaterial( {
	color: 0xffffff,
	scale: 1,
	dashSize: 3,
	gapSize: 1,
} );
```

<a id="Constructor"></a>

## Constructor

### new LineDashedMaterial( parameters : Object )

Constructs a new line dashed material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="dashSize"></a>

### .dashSize : number

The size of the dash. This is both the gap with the stroke.

Default is `3`.

<a id="gapSize"></a>

### .gapSize : number

The size of the gap.

Default is `1`.

<a id="isLineDashedMaterial"></a>

### .isLineDashedMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="scale"></a>

### .scale : number

The scale of the dashed part of a line.

Default is `1`.

<a id="Source"></a>

## Source

[src/materials/LineDashedMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/LineDashedMaterial.js)
