> Three.js r187 · Addons / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MarchingCubes.html.md) · [API online](https://threejs.org/docs/pages/MarchingCubes.html)

<a id="MarchingCubes"></a>

# MarchingCubes

A marching cubes implementation.

Port of: [http://webglsamples.org/blob/blob.html](http://webglsamples.org/blob/blob.html)

<a id="Import"></a>

## Import

MarchingCubes is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MarchingCubes } from 'three/addons/objects/MarchingCubes.js';
```

<a id="Constructor"></a>

## Constructor

### new MarchingCubes( resolution : number, material : Material, enableUvs : boolean, enableColors : boolean, maxPolyCount : number )

Constructs a new marching cubes instance.

**resolution**

The effect's resolution.

**material**

The cube's material.

**enableUvs**

Whether texture coordinates should be animated or not.

Default is `false`.

**enableColors**

Whether colors should be animated or not.

Default is `false`.

**maxPolyCount**

The maximum size of the geometry buffers.

Default is `10000`.

<a id="Properties"></a>

## Properties

<a id="enableColors"></a>

### .enableColors : boolean

Whether colors should be animated or not.

Default is `false`.

<a id="enableUvs"></a>

### .enableUvs : boolean

Whether texture coordinates should be animated or not.

Default is `false`.

<a id="isMarchingCubes"></a>

### .isMarchingCubes : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="addBall"></a>

### .addBall( ballx : number, bally : number, ballz : number, strength : number, subtract : number, colors : Color )

Adds a reciprocal ball (nice and blobby) that, to be fast, fades to zero after a fixed distance, determined by strength and subtract.

**ballx**

The x-coordinate of the ball.

**bally**

The y-coordinate of the ball.

**ballz**

The z-coordinate of the ball.

**strength**

The strength factor.

**subtract**

The subtract factor.

**colors**

The color.

<a id="addPlaneX"></a>

### .addPlaneX( strength : number, subtract : number )

Adds a plane along the x-axis.

**strength**

The strength factor.

**subtract**

The subtract factor.

<a id="addPlaneY"></a>

### .addPlaneY( strength : number, subtract : number )

Adds a plane along the y-axis.

**strength**

The strength factor.

**subtract**

The subtract factor.

<a id="addPlaneZ"></a>

### .addPlaneZ( strength : number, subtract : number )

Adds a plane along the z-axis.

**strength**

The strength factor.

**subtract**

The subtract factor.

<a id="blur"></a>

### .blur( intensity : number )

Applies a blur with the given intensity.

**intensity**

The intensity of the blur.

Default is `1`.

<a id="getCell"></a>

### .getCell( x : number, y : number, z : number ) : number

Returns the cell value for the given coordinates.

**x**

The x value.

**y**

The y value.

**z**

The z value.

**Returns:** The value.

### .reset()

Resets the effect.

<a id="setCell"></a>

### .setCell( x : number, y : number, z : number, value : number )

Sets the cell value for the given coordinates.

**x**

The x value.

**y**

The y value.

**z**

The z value.

**value**

The value to set.

### .update()

Updates the effect.

<a id="Source"></a>

## Source

[examples/jsm/objects/MarchingCubes.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/objects/MarchingCubes.js)
