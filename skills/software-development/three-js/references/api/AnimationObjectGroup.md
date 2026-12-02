> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationObjectGroup.html.md) · [API online](https://threejs.org/docs/pages/AnimationObjectGroup.html)

<a id="AnimationObjectGroup"></a>

# AnimationObjectGroup

A group of objects that receives a shared animation state.

Usage:

*   Add objects you would otherwise pass as 'root' to the constructor or the .clipAction method of AnimationMixer.
*   Instead pass this object as 'root'.
*   You can also add and remove objects later when the mixer is running.

Note:

*   Objects of this class appear as one object to the mixer, so cache control of the individual objects must be done on the group.

Limitation:

*   The animated properties must be compatible among the all objects in the group.
*   A single property can either be controlled through a target group or directly, but not both.

<a id="Constructor"></a>

## Constructor

### new AnimationObjectGroup( …arguments : Object3D )

Constructs a new animation group.

**arguments**

An arbitrary number of 3D objects that share the same animation state.

<a id="Properties"></a>

## Properties

<a id="isAnimationObjectGroup"></a>

### .isAnimationObjectGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="uuid"></a>

### .uuid : string (readonly)

The UUID of the 3D object.

<a id="Methods"></a>

## Methods

<a id="add"></a>

### .add( …arguments : Object3D )

Adds an arbitrary number of objects to this animation group.

**arguments**

The 3D objects to add.

<a id="remove"></a>

### .remove( …arguments : Object3D )

Removes an arbitrary number of objects to this animation group

**arguments**

The 3D objects to remove.

<a id="uncache"></a>

### .uncache( …arguments : Object3D )

Deallocates all memory resources for the passed 3D objects of this animation group.

**arguments**

The 3D objects to uncache.

<a id="Source"></a>

## Source

[src/animation/AnimationObjectGroup.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/AnimationObjectGroup.js)
