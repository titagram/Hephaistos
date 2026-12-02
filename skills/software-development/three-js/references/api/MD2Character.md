> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MD2Character.html.md) · [API online](https://threejs.org/docs/pages/MD2Character.html)

<a id="MD2Character"></a>

# MD2Character

This class represents a management component for animated MD2 character assets.

<a id="Import"></a>

## Import

MD2Character is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MD2Character } from 'three/addons/misc/MD2Character.js';
```

<a id="Constructor"></a>

## Constructor

### new MD2Character()

Constructs a new MD2 character.

<a id="Properties"></a>

## Properties

<a id="activeAnimationClipName"></a>

### .activeAnimationClipName : string

The name of the active animation clip.

Default is `null`.

<a id="animationFPS"></a>

### .animationFPS : number

The FPS

Default is `6`.

<a id="meshBody"></a>

### .meshBody : Mesh

The body mesh.

Default is `null`.

<a id="meshWeapon"></a>

### .meshWeapon : Mesh

The weapon mesh.

Default is `null`.

<a id="mixer"></a>

### .mixer : AnimationMixer

The animation mixer.

Default is `null`.

<a id="root"></a>

### .root : Object3D

The root 3D object

<a id="scale"></a>

### .scale : number

The mesh scale.

Default is `1`.

<a id="skinsBody"></a>

### .skinsBody : Array.<Texture>

The body skins.

<a id="skinsWeapon"></a>

### .skinsWeapon : Array.<Texture>

The weapon skins.

<a id="weapons"></a>

### .weapons : Array.<Mesh>

The weapon meshes.

<a id="Methods"></a>

## Methods

<a id="loadParts"></a>

### .loadParts( config : Object )

Loads the character model for the given config.

**config**

The config which defines the model and textures paths.

<a id="onLoadComplete"></a>

### .onLoadComplete()

The `onLoad` callback function.

<a id="setAnimation"></a>

### .setAnimation( clipName : string )

Sets the defined animation clip as the active animation.

**clipName**

The name of the animation clip.

<a id="setPlaybackRate"></a>

### .setPlaybackRate( rate : number )

Sets the animation playback rate.

**rate**

The playback rate to set.

<a id="setSkin"></a>

### .setSkin( index : number )

Sets the skin defined by the given skin index. This will result in a different texture for the body mesh.

**index**

The skin index.

<a id="setWeapon"></a>

### .setWeapon( index : number )

Sets the weapon defined by the given weapon index. This will result in a different weapon hold by the character.

**index**

The weapon index.

<a id="setWireframe"></a>

### .setWireframe( wireframeEnabled : boolean )

Sets the wireframe material flag.

**wireframeEnabled**

Whether to enable wireframe rendering or not.

<a id="syncWeaponAnimation"></a>

### .syncWeaponAnimation()

Synchronizes the weapon with the body animation.

<a id="update"></a>

### .update( delta : number )

Updates the animations of the mesh. Must be called inside the animation loop.

**delta**

The delta time in seconds.

<a id="Source"></a>

## Source

[examples/jsm/misc/MD2Character.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/MD2Character.js)
