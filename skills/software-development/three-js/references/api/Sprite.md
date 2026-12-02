> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Sprite.html.md) · [API online](https://threejs.org/docs/pages/Sprite.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Sprite"></a>

# Sprite

A sprite is a plane that always faces towards the camera, generally with a partially transparent texture applied.

Sprites do not cast shadows, setting [Object3D#castShadow](Object3D.md#castShadow) to `true` will have no effect.

## Code Example

```js
const map = new THREE.TextureLoader().load( 'sprite.png' );
const material = new THREE.SpriteMaterial( { map: map } );
const sprite = new THREE.Sprite( material );
scene.add( sprite );
```

<a id="Constructor"></a>

## Constructor

### new Sprite( material : SpriteMaterial | SpriteNodeMaterial )

Constructs a new sprite.

**material**

The sprite material.

<a id="Properties"></a>

## Properties

<a id="center"></a>

### .center : Vector2

The sprite's anchor point, and the point around which the sprite rotates. A value of `(0.5, 0.5)` corresponds to the midpoint of the sprite. A value of `(0, 0)` corresponds to the lower left corner of the sprite.

Default is `(0.5,0.5)`.

<a id="count"></a>

### .count : number

The number of instances of this sprite. Can only be used with [WebGPURenderer](WebGPURenderer.md).

Default is `1`.

<a id="geometry"></a>

### .geometry : BufferGeometry

The sprite geometry.

<a id="isSprite"></a>

### .isSprite : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="material"></a>

### .material : SpriteMaterial | SpriteNodeMaterial

The sprite material.

<a id="Methods"></a>

## Methods

<a id="intersectsFrustum"></a>

### .intersectsFrustum( frustum : Frustum | FrustumArray ) : boolean

Returns `true` if this sprite intersects the given frustum.

**frustum**

The frustum to test.

**Overrides:** [Object3D#intersectsFrustum](Object3D.md#intersectsFrustum)

**Returns:** Whether this sprite intersects the given frustum or not.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and this sprite.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Object3D#raycast](Object3D.md#raycast)

<a id="Source"></a>

## Source

[src/objects/Sprite.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Sprite.js)
