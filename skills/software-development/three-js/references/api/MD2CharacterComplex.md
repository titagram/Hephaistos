> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MD2CharacterComplex.html.md) · [API online](https://threejs.org/docs/pages/MD2CharacterComplex.html)

<a id="MD2CharacterComplex"></a>

# MD2CharacterComplex

This class represents a management component for animated MD2 character assets. It provides a larger API compared to [MD2Character](MD2Character.md).

<a id="Import"></a>

## Import

MD2CharacterComplex is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MD2CharacterComplex } from 'three/addons/misc/MD2CharacterComplex.js';
```

<a id="Constructor"></a>

## Constructor

### new MD2CharacterComplex()

Constructs a new MD2 character.

<a id="Properties"></a>

## Properties

<a id="angularSpeed"></a>

### .angularSpeed : number

The character's angular speed.

Default is `2.5`.

<a id="animationFPS"></a>

### .animationFPS : number

The FPS

Default is `6`.

<a id="backAcceleration"></a>

### .backAcceleration : number

The character's back acceleration.

Default is `600`.

<a id="controls"></a>

### .controls : Object

The movement controls.

Default is `null`.

<a id="currentSkin"></a>

### .currentSkin : Texture

The current skin.

Default is `undefined`.

<a id="frontAcceleration"></a>

### .frontAcceleration : number

The character's front acceleration.

Default is `600`.

<a id="frontDeceleration"></a>

### .frontDeceleration : number

The character's front deceleration.

Default is `600`.

<a id="maxReverseSpeed"></a>

### .maxReverseSpeed : number

The character's maximum reverse speed.

Default is `- 275`.

<a id="maxSpeed"></a>

### .maxSpeed : number

The character's maximum speed.

Default is `275`.

<a id="meshBody"></a>

### .meshBody : Mesh

The body mesh.

Default is `null`.

<a id="meshWeapon"></a>

### .meshWeapon : Mesh

The weapon mesh.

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

<a id="transitionFrames"></a>

### .transitionFrames : number

The transition frames.

Default is `15`.

<a id="weapons"></a>

### .weapons : Array.<Mesh>

The weapon meshes.

<a id="Methods"></a>

## Methods

<a id="enableShadows"></a>

### .enableShadows( enable : boolean )

Toggles shadow casting and receiving on the character's meshes.

**enable**

Whether to enable shadows or not.

<a id="loadParts"></a>

### .loadParts( config : Object )

Loads the character model for the given config.

**config**

The config which defines the model and textures paths.

<a id="setAnimation"></a>

### .setAnimation( animationName : string )

Sets the defined animation clip as the active animation.

**animationName**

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

<a id="setVisible"></a>

### .setVisible( enable : boolean )

Toggles visibility on the character's meshes.

**enable**

Whether the character is visible or not.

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

<a id="shareParts"></a>

### .shareParts( original : MD2CharacterComplex )

Shares certain resources from a different character model.

**original**

The original MD2 character.

<a id="updateAnimations"></a>

### .updateAnimations( delta : number )

Updates the animations of the mesh. Must be called inside the animation loop.

**delta**

The delta time in seconds.

<a id="updateBehaviors"></a>

### .updateBehaviors()

Updates the animation state based on the control inputs.

<a id="updateMovementModel"></a>

### .updateMovementModel( delta : number )

Transforms the character model based on the control input.

**delta**

The delta time in seconds.

<a id="Source"></a>

## Source

[examples/jsm/misc/MD2CharacterComplex.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/MD2CharacterComplex.js)
