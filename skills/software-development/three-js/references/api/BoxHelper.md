> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BoxHelper.html.md) · [API online](https://threejs.org/docs/pages/BoxHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="BoxHelper"></a>

# BoxHelper

Helper object to graphically show the world-axis-aligned bounding box around an object. The actual bounding box is handled with [Box3](Box3.md), this is just a visual helper for debugging. It can be automatically resized with [BoxHelper#update](#update) when the object it's created from is transformed. Note that the object must have a geometry for this to work, so it won't work with sprites.

## Code Example

```js
const sphere = new THREE.SphereGeometry();
const object = new THREE.Mesh( sphere, new THREE.MeshBasicMaterial( 0xff0000 ) );
const box = new THREE.BoxHelper( object, 0xffff00 );
scene.add( box );
```

<a id="Constructor"></a>

## Constructor

### new BoxHelper( object : Object3D, color : number | Color | string )

Constructs a new box helper.

**object**

The 3D object to show the world-axis-aligned bounding box.

**color**

The box's color.

Default is `0xffff00`.

<a id="Properties"></a>

## Properties

<a id="object"></a>

### .object : Object3D

The 3D object being visualized.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

<a id="setFromObject"></a>

### .setFromObject( object : Object3D ) : BoxHelper

Updates the wireframe box for the passed object.

**object**

The 3D object to create the helper for.

**Returns:** A reference to this instance.

### .update()

Updates the helper's geometry to match the dimensions of the object, including any children.

<a id="Source"></a>

## Source

[src/helpers/BoxHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/BoxHelper.js)
