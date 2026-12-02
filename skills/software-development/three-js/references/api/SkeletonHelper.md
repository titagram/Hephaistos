> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SkeletonHelper.html.md) · [API online](https://threejs.org/docs/pages/SkeletonHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="SkeletonHelper"></a>

# SkeletonHelper

A helper object to assist with visualizing a [Skeleton](Skeleton.md).

## Code Example

```js
const helper = new THREE.SkeletonHelper( skinnedMesh );
scene.add( helper );
```

<a id="Constructor"></a>

## Constructor

### new SkeletonHelper( object : Object3D )

Constructs a new skeleton helper.

**object**

Usually an instance of [SkinnedMesh](SkinnedMesh.md). However, any 3D object can be used if it represents a hierarchy of bones (see [Bone](Bone.md)).

<a id="Properties"></a>

## Properties

<a id="bones"></a>

### .bones : Array.<Bone>

The list of bones that the helper visualizes.

<a id="isSkeletonHelper"></a>

### .isSkeletonHelper : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="root"></a>

### .root : Object3D

The object being visualized.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

<a id="setColors"></a>

### .setColors( color1 : Color, color2 : Color ) : SkeletonHelper

Defines the colors of the helper.

**color1**

The first line color for each bone.

**color2**

The second line color for each bone.

**Returns:** A reference to this helper.

<a id="Source"></a>

## Source

[src/helpers/SkeletonHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/SkeletonHelper.js)
