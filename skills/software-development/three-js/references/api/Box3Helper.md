> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Box3Helper.html.md) · [API online](https://threejs.org/docs/pages/Box3Helper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="Box3Helper"></a>

# Box3Helper

A helper object to visualize an instance of [Box3](Box3.md).

## Code Example

```js
const box = new THREE.Box3();
box.setFromCenterAndSize( new THREE.Vector3( 1, 1, 1 ), new THREE.Vector3( 2, 1, 3 ) );
const helper = new THREE.Box3Helper( box, 0xffff00 );
scene.add( helper )
```

<a id="Constructor"></a>

## Constructor

### new Box3Helper( box : Box3, color : number | Color | string )

Constructs a new box3 helper.

**box**

The box to visualize.

**color**

The box's color.

Default is `0xffff00`.

<a id="Properties"></a>

## Properties

<a id="box"></a>

### .box : Box3

The box being visualized.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

<a id="Source"></a>

## Source

[src/helpers/Box3Helper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/Box3Helper.js)
