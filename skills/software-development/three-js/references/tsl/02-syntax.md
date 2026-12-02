> Three.js r187 · [Fonte](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/tsl/content/Guide.md) · [Guida interattiva](https://threejs.org/tsl/)

# Syntax

- [Node Material](#node-material)
- [Method Chaining](#method-chaining)
- [Swizzle](#swizzle)
- [Constants and Conversions](#constants-and-conversions)
- [Operators](#operators)
- [Math](#math)
- [Function](#function)
- [Assignments](#assignments)
- [Variables](#variables)
- [Properties](#properties)
- [Array](#array)
- [Struct](#struct)
- [Control Flow](#control-flow)
- [Shader Stages](#shader-stages)
- [Lifecycle](#lifecycle)
- [Atomic](#atomic)

## Node Material

`NodeMaterial` is the core foundation for shader creation and material rendering in Three.js when using WebGPU and TSL.

It constructs a dynamic, modular node graph where every property—from diffuse colors and normal maps to physical properties and vertex displacement—is expressed as a composable TSL node.

**Playground example:** NodeMaterial Showcase (`nodeMaterialExample`)

### How NodeMaterial Works

In Three.js WebGPU, standard material classes (`MeshStandardMaterial`, `MeshPhysicalMaterial`, `MeshBasicMaterial`, etc.) automatically inherit from or map to their `*NodeMaterial` counterparts (`MeshStandardNodeMaterial`, `MeshPhysicalNodeMaterial`, `MeshBasicNodeMaterial`, etc.).

This means you can assign TSL nodes directly to any material's `*Node` properties while retaining full compatibility with standard material properties (like `.roughness`, `.metalness`, and `.map`).

```js
import * as THREE from 'three';
import { color, sin, time, uv } from 'three/tsl';

// Works with both standard and explicit node material constructors
const material = new THREE.MeshStandardNodeMaterial();

// 1. Procedural color via colorNode
material.colorNode = color( 0x00aaff ).mul( sin( time ).mul( 0.5 ).add( 0.5 ) );

// 2. Dynamic roughness via roughnessNode
material.roughnessNode = uv().y;
material.metalness = 0.8;
```

### Node Material Inputs

`NodeMaterial` provides modular node slots (`*Node`) that control and override individual stages of the shader pipeline—including surface color, vertex displacement, lighting evaluation, shadows, and alpha testing:

**NodeMaterial**

**`.colorNode : vec3`** — Diffuse / base surface color. Overrides `color` and `map`.


**`.positionNode : vec3`** — Local vertex displacement before model-view transformation.


**`.normalNode : vec3`** — Surface normal direction in view space. Overrides `normalMap` and `bumpMap`.


**`.opacityNode : float`** — Surface alpha / opacity value. Overrides `opacity` and `alphaMap`.


**`.alphaTestNode : float`** — Threshold for discarding transparent fragments.


**`.emissiveNode : vec3`** — Emissive light color emitted by the surface.


**`.envNode : vec3`** — Custom environment reflections and PBR IBL lighting.


**`.aoNode : float`** — Ambient occlusion influence on diffuse and ambient light.


**`.outputNode : vec4`** — Final output color composite, retaining lighting evaluation.


**`.fragmentNode : vec4`** — Complete override of the fragment shader stage.


**`.vertexNode : vec4`** — Complete override of the vertex shader stage.


**`.depthNode : float`** — Custom fragment depth written to the depth buffer.


**`.backdropNode : vec3`** — Background texture sampled behind transparent surfaces.


**`.backdropAlphaNode : float`** — Modulates the influence of `backdropNode` on outgoing light.


**`.lightsNode : LightsNode`** — Selective lighting node restricting which scene lights illuminate the material.


**`.castShadowNode : vec4`** — Defines custom color and opacity for cast shadows. Requires `renderer.shadowMap.transmitted = true`.


**`.receivedShadowNode : FunctionNode<vec4>`** — Custom shading logic or function `Fn( ( [ shadow ] ) => ... )` for received shadows.


**`.castShadowPositionNode : vec3`** — Overrides local vertex position used during shadow map depth projection.


**`.receivedShadowPositionNode : vec3`** — Overrides world position used when sampling received shadow maps.


**`.maskNode : bool`** — Discards surface fragments if the mask evaluates to `false`.


**`.maskShadowNode : bool`** — Alpha mask node applied during the shadow pass to discard shadow fragments.




**MeshStandardNodeMaterial extends NodeMaterial**

**`.roughnessNode : float`** — Surface roughness factor (smooth vs rough surface).


**`.metalnessNode : float`** — Surface metalness factor (dielectric vs conductive metal).




**MeshPhysicalNodeMaterial extends MeshStandardNodeMaterial**

**`.clearcoatNode : float`** — Clearcoat layer intensity.


**`.clearcoatRoughnessNode : float`** — Clearcoat layer roughness factor.


**`.clearcoatNormalNode : vec3`** — Normal direction override for the clearcoat layer.


**`.sheenNode : vec3`** — Sheen layer tint color.


**`.sheenRoughnessNode : float`** — Sheen layer roughness factor.


**`.transmissionNode : float`** — Optical transmission factor through transparent media.


**`.thicknessNode : float`** — Volume thickness for transmission and subsurface scattering.


**`.iorNode : float`** — Index of Refraction (IOR) for physical reflections and refractions.


**`.iridescenceNode : float`** — Thin-film iridescence layer intensity.


**`.iridescenceIORNode : float`** — Index of refraction for the thin-film iridescence layer.


**`.iridescenceThicknessNode : float`** — Physical thickness of the thin-film layer in nanometers. Overrides `iridescenceThicknessMinimum`, `iridescenceThicknessMaximum` and `iridescenceThicknessMap`.


**`.diffuseRoughnessNode : float`** — Diffuse roughness for the Energy-Preserving Oren-Nayar (EON) diffuse BRDF. Overrides `diffuseRoughness` and `diffuseRoughnessMap`.


**`.specularColorNode : vec3`** — Specular highlight tint color.


**`.specularIntensityNode : float`** — Specular reflection intensity factor.


**`.anisotropyNode : vec2`** — Directional anisotropy vector for brushed metal surfaces.


**`.dispersionNode : float`** — Chromatic dispersion (Abbe number) splitting light into spectral colors.


**`.attenuationColorNode : vec3`** — Medium absorption color for light traveling through the volume.


**`.attenuationDistanceNode : float`** — Distance light must travel through the medium to reach attenuation color.


**MeshSSSNodeMaterial extends MeshPhysicalNodeMaterial**

**`.thicknessColorNode : vec3`** — Subsurface scattering color node. Assigning a node enables the SSS lighting model.


**`.thicknessDistortionNode : float`** — Normal distortion factor directing light around surface curvature.


**`.thicknessAmbientNode : float`** — Minimum ambient subsurface light level scattered within the volume.


**`.thicknessAttenuationNode : float`** — Distance attenuation factor for light traveling through the medium.


**`.thicknessPowerNode : float`** — Exponent controlling the forward-scattering cone focus.


**`.thicknessScaleNode : float`** — Multiplier scaling overall subsurface illumination intensity.




**MeshPhongNodeMaterial extends NodeMaterial**

**`.specularNode : vec3`** — Specular highlight color.


**`.shininessNode : float`** — Shininess exponent controlling the sharpness of specular highlights.




**PointsNodeMaterial extends NodeMaterial**

**`.sizeNode : float`** — Point size in pixels or world units.




> AI: `MeshPhysicalMaterial.iridescenceThicknessRange` is deprecated since r187. Use `iridescenceThicknessMinimum` and `iridescenceThicknessMaximum` instead, or override the value with `iridescenceThicknessNode`. `emissiveNode` is also available on `MeshLambertNodeMaterial`, `MeshPhongNodeMaterial` and `MeshToonNodeMaterial`.

### Modifying vs Overriding Inputs

When you assign a node to a slot like `material.colorNode`, it completely replaces the default color calculation. If you instead want to **tint or modulate** the material's existing textures and properties, use **Material Accessor Nodes** (such as `materialColor`, `materialRoughness`, `materialNormal`):

```js
import { materialColor, materialRoughness, color, float } from 'three/tsl';

// Modulate the existing texture map by multiplying with a custom tint
material.colorNode = materialColor.mul( color( 0xff5500 ) );

// Scale existing roughness map values
material.roughnessNode = materialRoughness.mul( float( 0.5 ) );
```

See the [Material Inputs](10-material.md#material-inputs) page for the full list of material accessor nodes and how they reactively evaluate textures, factors, and colors.

For **MRT (Multiple Render Targets)** and **Post-Processing**, it is recommended to use [Properties](#properties) (such as `diffuseColor`, `roughness`, `metalness`, `normalView`, `output`) instead, as they capture the internal evaluated variables computed during lighting execution.

> IA: In WebGPU, all standard Three.js materials are automatically node-ready and support `*Node` properties (such as `.colorNode`, `.roughnessNode`, `.positionNode`). When modifying existing material maps instead of replacing them, use accessor nodes like `materialColor` and `materialNormal`. For MRT attachments and post-processing passes, prefer using [Properties](#properties) (`diffuseColor`, `roughness`, `output`).

**Sorgente playground (`nodeMaterialExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { normalView, positionLocal, time, color, vec3, mix } from 'three/tsl';

// 1. Holographic spectral coordinates
const spectralCoord = normalView.z
	.mul( 3.0 )
	.add( positionLocal.y.mul( 5.0 ) )
	.add( time.mul( 0.6 ) );

// 2. Full-spectrum continuous rainbow
const rainbow = vec3(
	spectralCoord.cos(),
	spectralCoord.add( 2.094 ).cos(),
	spectralCoord.add( 4.188 ).cos()
).mul( 0.5 ).add( 0.5 );

// 3. Smooth transition from Cyber Blue to Full Rainbow spectrum
const cyberBlue = color( 0x00d4ff );
const colorCycle = time.mul( 0.5 ).sin().mul( 0.5 ).add( 0.5 );
const holoColor = mix( cyberBlue, rainbow, colorCycle );

// 4. Holographic scanlines & subtle projector flicker
const scanline = positionLocal.y.mul( 35.0 ).sub( time.mul( 2.5 ) ).sin().mul( 0.5 ).add( 0.5 );
const flicker = time.mul( 25.0 ).sin().mul( 0.03 ).add( 0.97 );

// 5. View-angle Fresnel glow
const fresnel = normalView.z.oneMinus().pow( 2.0 );

// 6. Composite glowing hologram beam
const holoBeam = holoColor.mul( scanline.mul( 0.5 ).add( 0.5 ) ).mul( flicker );

model.material.transparent = true;
model.material.side = THREE.DoubleSide;
model.material.colorNode = holoColor.mul( 0.2 );
model.material.emissiveNode = holoBeam.mul( fresnel.mul( 2.2 ).add( scanline.mul( 0.6 ) ) );
model.material.opacityNode = fresnel.mul( 0.7 ).add( scanline.mul( 0.2 ) ).add( 0.15 );
model.material.roughness = 0.1;
model.material.metalness = 0.8;
```


## Method Chaining

Method chaining includes operators, converters, math, and core functions. These methods can be chained on any `Node`.

Example:

`oneMinus()` is a mathematical function like `abs()`, `sin()`, `cos()`, etc.

This example uses `.oneMinus()` as a built-in method on the node class that returns a new node, instead of a classic C-style function like `oneMinus( node.x )`. You can use `node.x.oneMinus()` directly.

> IA: Prefer using **method chaining** (e.g., `node.mul( 1 ).add( 1 )`) for mathematical operations and operators to avoid redundant top-level imports. Never import methods that are only used via chaining (such as `mul`, `add`, `sub`, `div`, `sin`, `cos`, etc.) from `'three/tsl'` to prevent unnecessary imports.

```tsl
import 'scenes/shaderball';
import * as THREE from 'three';
import { texture, uniform } from 'three/tsl';

// Load texture
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
map.wrapS = THREE.RepeatWrapping;
map.wrapT = THREE.RepeatWrapping;

const contrast = uniform( 1.5 );
const brightness = uniform( 0.0 );

model.material.colorNode = texture( map ).mul( contrast ).add( brightness );
```


## Swizzle

Swizzling is the technique that allows you to access, reorder, or duplicate the components of a vector using a specific notation within TSL. This is done by combining the identifiers:

```js
const original = vec3( 1.0, 2.0, 3.0 ); // (x, y, z)
const swizzled = original.zyx; // swizzled = (3.0, 2.0, 1.0)
```

It is possible to use `xyzw`, `rgba`, or `stpq`.

```tsl
import 'scenes/shaderball';
import { vec3 } from 'three/tsl';

const color = vec3( 0.0, 0.0, 1.0 ); // blue

// swizzle to color the sphere
model.material.colorNode = color.bgr; // turns blue into red!
```


## Constants and Conversions

Input functions can be used to create constants and do explicit conversions.

> Note: Conversions are also performed automatically if the output and input are of different types.

**`float( value ) : float`** — Convert or create a float node.

- **value**: `Node | number`


**`int( value ) : int`** — Convert or create an integer node.

- **value**: `Node | number`


**`uint( value ) : uint`** — Convert or create an unsigned integer node.

- **value**: `Node | number`


**`bool( value ) : bool`** — Convert or create a boolean node.

- **value**: `Node | boolean`


**`color( ...value ) : color`** — Convert or create a color node.

- **...value**: `Node | Color | string | number`


**`vec2( ...value ) : vec2`** — Convert or create a Vector2 node.

- **...value**: `Node | Vector2 | number`


**`vec3( ...value ) : vec3`** — Convert or create a Vector3 node.

- **...value**: `Node | Vector3 | number`


**`vec4( ...value ) : vec4`** — Convert or create a Vector4 node.

- **...value**: `Node | Vector4 | number`


**`mat2( ...value ) : mat2`** — Convert or create a Matrix2 node.

- **...value**: `Node | Matrix2 | number`


**`mat3( ...value ) : mat3`** — Convert or create a Matrix3 node.

- **...value**: `Node | Matrix3 | number`


**`mat4( ...value ) : mat4`** — Convert or create a Matrix4 node.

- **...value**: `Node | Matrix4 | number`


**`ivec2( ...value ) : ivec2`** — Convert or create an integer Vector2 node.

- **...value**: `Node | number`


**`ivec3( ...value ) : ivec3`** — Convert or create an integer Vector3 node.

- **...value**: `Node | number`


**`ivec4( ...value ) : ivec4`** — Convert or create an integer Vector4 node.

- **...value**: `Node | number`


**`uvec2( ...value ) : uvec2`** — Convert or create an unsigned integer Vector2 node.

- **...value**: `Node | number`


**`uvec3( ...value ) : uvec3`** — Convert or create an unsigned integer Vector3 node.

- **...value**: `Node | number`


**`uvec4( ...value ) : uvec4`** — Convert or create an unsigned integer Vector4 node.

- **...value**: `Node | number`


**`bvec2( ...value ) : bvec2`** — Convert or create a boolean Vector2 node.

- **...value**: `Node | boolean`


**`bvec3( ...value ) : bvec3`** — Convert or create a boolean Vector3 node.

- **...value**: `Node | boolean`


**`bvec4( ...value ) : bvec4`** — Convert or create a boolean Vector4 node.

- **...value**: `Node | boolean`


Example:

```js
import { vec2, positionWorld } from 'three/tsl';

// constant
material.colorNode = vec2( 0.5, 0.5 );

// three.js object
material.colorNode = vec2( new THREE.Vector2( 0.5, 0.5 ) );

// conversion
material.colorNode = vec2( positionWorld ); // result positionWorld.xy
```

### Method chaining conversions

It is also possible to perform conversions using the **method chaining**:

**`.toFloat() : float`** — Convert the node value to float.


**`.toInt() : int`** — Convert the node value to integer.


**`.toUint() : uint`** — Convert the node value to unsigned integer.


**`.toBool() : bool`** — Convert the node value to boolean.


**`.toColor() : color`** — Convert the node value to color.


**`.toVec2() : vec2`** — Convert the node value to Vector2.


**`.toVec3() : vec3`** — Convert the node value to Vector3.


**`.toVec4() : vec4`** — Convert the node value to Vector4.


**`.toMat2() : mat2`** — Convert the node value to Matrix2.


**`.toMat3() : mat3`** — Convert the node value to Matrix3.


**`.toMat4() : mat4`** — Convert the node value to Matrix4.


**`.toIVec2() : ivec2`** — Convert the node value to integer Vector2.


**`.toIVec3() : ivec3`** — Convert the node value to integer Vector3.


**`.toIVec4() : ivec4`** — Convert the node value to integer Vector4.


**`.toUVec2() : uvec2`** — Convert the node value to unsigned integer Vector2.


**`.toUVec3() : uvec3`** — Convert the node value to unsigned integer Vector3.


**`.toUVec4() : uvec4`** — Convert the node value to unsigned integer Vector4.


**`.toBVec2() : bvec2`** — Convert the node value to boolean Vector2.


**`.toBVec3() : bvec3`** — Convert the node value to boolean Vector3.


**`.toBVec4() : bvec4`** — Convert the node value to boolean Vector4.


Example:

```js
import { positionWorld } from 'three/tsl';

// conversion
material.colorNode = positionWorld.toVec2(); // result positionWorld.xy
```

```tsl
import 'scenes/shaderball';
import { color } from 'three/tsl';

// cornflower blue
model.material.colorNode = color( 0x1e90ff );
```

> IA: In TSL, wrapping numeric literals with `float( 1.0 )` is only necessary when using **method chaining** (e.g., `float( 1 ).div( ... )`) or when assigning directly as material node inputs (such as `material.colorNode = float( 1 )`). For function parameters like `sin( 1 )`, `cos( 0.5 )`, or `mul( uv(), 10 )`, primitive numbers are automatically converted into nodes.

> AI: Since r187, explicit integer constants are truncated instead of rounded: `int( 1.5 )` is `1`, `int( - 1.5 )` is `-1` and `uint( 0.6 )` is `0u`. See the Type Promotion section of [Operators](#operators) for how plain JavaScript numbers adapt to the other operand.



## Operators

TSL nodes support all standard mathematical, logical, and bitwise operators as chainable methods:

**`.add( ...value ) : Node`** — Return the addition of two or more values.

- **...value**: `Node | number`


**`.sub( value ) : Node`** — Return the subtraction of two or more values.

- **value**: `Node | number`


**`.mul( value ) : Node`** — Return the multiplication of two or more values.

- **value**: `Node | number`


**`.div( value ) : Node`** — Return the division of two or more values.

- **value**: `Node | number`


**`.mod( value ) : Node`** — Computes the remainder of dividing the first node by the second.

- **value**: `Node | number`


**`.equal( value ) : bool`** — Checks if two nodes are equal.

- **value**: `Node | number | boolean`


**`.notEqual( value ) : bool`** — Checks if two nodes are not equal.

- **value**: `Node | number | boolean`


**`.lessThan( value ) : bool`** — Checks if the first node is less than the second.

- **value**: `Node | number | boolean`


**`.greaterThan( value ) : bool`** — Checks if the first node is greater than the second.

- **value**: `Node | number | boolean`


**`.lessThanEqual( value ) : bool`** — Checks if the first node is less than or equal to the second.

- **value**: `Node | number | boolean`


**`.greaterThanEqual( value ) : bool`** — Checks if the first node is greater than or equal to the second.

- **value**: `Node | number | boolean`


**`.and( value ) : bool`** — Performs logical AND on two nodes.

- **value**: `Node | boolean`


**`.or( value ) : bool`** — Performs logical OR on two nodes.

- **value**: `Node | boolean`


**`.not( value ) : bool`** — Performs logical NOT on a node.

- **value**: `Node | boolean`


**`.xor( value ) : bool`** — Performs logical XOR on two nodes.

- **value**: `Node | boolean`


**`.bitAnd( value ) : Node`** — Performs bitwise AND on two nodes.

- **value**: `Node | number`


**`.bitNot( value ) : Node`** — Performs bitwise NOT on a node.

- **value**: `Node | number`


**`.bitOr( value ) : Node`** — Performs bitwise OR on two nodes.

- **value**: `Node | number`


**`.bitXor( value ) : Node`** — Performs bitwise XOR on two nodes.

- **value**: `Node | number`


**`.shiftLeft( value ) : Node`** — Shifts a node to the left.

- **value**: `Node | number`


**`.shiftRight( value ) : Node`** — Shifts a node to the right.

- **value**: `Node | number`


```tsl
import 'scenes/shaderball';
import { color } from 'three/tsl';

// simple color manipulation using operators
const red = color( 1.0, 0.0, 0.0 );
const blue = color( 0.0, 0.0, 1.0 );

// Mix the two colors using add and mul operators
const mixedColor = red.mul( 0.5 ).add( blue.mul( 0.5 ) ); // results in purple!

model.material.colorNode = mixedColor;
```

### Type Promotion

Operators and math functions resolve a common component type for all their inputs:

- **Explicit types** promote to the broader component type, in either operand order: `bool` < `uint` < `int` < `float`. For example, `int( 1 ).mul( float( 0.5 ) )` and `float( 0.5 ).mul( int( 1 ) )` are both `float`.
- **Plain JavaScript numbers** are *weak* constants: they adopt the type of the other operand instead of forcing `float`. For example, `int( 2 ).add( 1 )` stays `int` and `instanceIndex.div( 64 )` performs an unsigned integer division.
- Weak numbers are truncated like other integer constants when they adopt an integer type. Only values out of the integer range promote it, e.g. `uint( 1 ).add( - 1 )` is `int`.
- Inputs consisting only of weak numbers default to `float`, e.g. `mul( 1, 2 )`.
- Float-only math functions such as `pow()` or `sin()` promote integer arguments to `float`, while integer-compatible functions such as `max()` or `clamp()` keep them as integers.

```js
import { float, instanceIndex, uint } from 'three/tsl';

const row = instanceIndex.div( 64 ); // uint: integer division
const half = uint( 1 ).mul( 0.5 ); // uint: 0.5 is truncated to 0u
const ratio = instanceIndex.toFloat().mul( 0.5 ); // float
const mixed = instanceIndex.mul( float( 0.5 ) ); // float: explicit float promotes the integer
```

> AI: Before r187, any plain number in an operation with an integer node promoted the result to `float`. Since r187, plain numbers adopt the integer type, so fractional literals are truncated: `instanceIndex.mul( 0.5 )` is `instanceIndex * 0u`. When migrating, convert integer nodes with `.toFloat()` or wrap fractional literals with `float()` whenever floating-point math is intended, and remove manual conversions that only existed to force integer math.


## Math

TSL provides all standard mathematical constants and functions as both direct functions and chainable methods:

### Constants

**`EPSILON : float`** — Small floating-point precision value `1e-6`.


**`INFINITY : float`** — Represents positive infinity.


**`PI : float`** — Mathematical constant π `3.141592653589793`.


**`TWO_PI : float`** — Two times π `6.283185307179586`.


**`HALF_PI : float`** — Half of π `1.5707963267948966`.


### Functions

**`abs( x ) : Node`** — Computes the absolute value of `x`.

- **x**: `Node | number` - Input value or node.


**`acos( x ) : Node`** — Computes the arccosine of `x` in radians.

- **x**: `Node | number` - Input value or node in range `[-1, 1]`.


**`all( x ) : bool`** — Returns `true` if all components of `x` are non-zero or true.

- **x**: `Node` - Vector node.


**`any( x ) : bool`** — Returns `true` if any component of `x` is non-zero or true.

- **x**: `Node` - Vector node.


**`asin( x ) : Node`** — Computes the arcsine of `x` in radians.

- **x**: `Node | number` - Input value or node in range `[-1, 1]`.


**`atan( y, x? ) : Node`** — Computes the arc-tangent of `y` or `y / x` in radians.

- **y**: `Node | number` - Y coordinate or single tangent ratio.
- **x**: `Node | number` - (Optional) X coordinate for two-argument arc-tangent (`atan2`).


**`bitcast( x, type ) : Node`** — Reinterprets the bit pattern of `x` as a different type without type conversion.

- **x**: `Node` - Input node.
- **type**: `string` - Target primitive type name (e.g. `'float'`, `'int'`, `'uint'`).


**`cbrt( x ) : Node`** — Computes the cube root of `x`.

- **x**: `Node | number` - Input value or node.


**`ceil( x ) : Node`** — Rounds `x` up to the nearest integer.

- **x**: `Node | number` - Input value or node.


**`clamp( x, min, max ) : Node`** — Constrains `x` to lie between `min` and `max`.

- **x**: `Node | number` - Value to constrain.
- **min**: `Node | number` - Lower bound.
- **max**: `Node | number` - Upper bound.


**`cos( x ) : Node`** — Computes the cosine of `x`.

- **x**: `Node | number` - Angle in radians.


**`cross( a, b ) : vec3`** — Computes the cross product of 3D vectors `a` and `b`.

- **a**: `vec3` - First 3D vector.
- **b**: `vec3` - Second 3D vector.


**`dFdx( p ) : Node`** — Computes the partial derivative of `p` with respect to screen X axis.

- **p**: `Node` - Input expression node.


**`dFdy( p ) : Node`** — Computes the partial derivative of `p` with respect to screen Y axis.

- **p**: `Node` - Input expression node.


**`degrees( radians ) : Node`** — Converts an angle from radians to degrees.

- **radians**: `Node | number` - Angle in radians.


**`difference( a, b ) : Node`** — Computes the absolute difference `|a - b|`.

- **a**: `Node | number` - First value or node.
- **b**: `Node | number` - Second value or node.


**`distance( a, b ) : float`** — Computes the Euclidean distance between two points `length(a - b)`.

- **a**: `Node` - First point or vector node.
- **b**: `Node` - Second point or vector node.


**`dot( a, b ) : float`** — Computes the dot product of vectors `a` and `b`.

- **a**: `Node` - First vector node.
- **b**: `Node` - Second vector node.


**`equals( a, b ) : bool`** — Returns `true` if `a` equals `b`.

- **a**: `Node | number` - First value or node.
- **b**: `Node | number` - Second value or node.


**`exp( x ) : Node`** — Computes the natural exponential e^`x`.

- **x**: `Node | number` - Input value or node.


**`exp2( x ) : Node`** — Computes `2` raised to the power of `x`.

- **x**: `Node | number` - Input value or node.


**`faceforward( N, I, Nref ) : vec3`** — Orients a normal vector to point away from a surface.

- **N**: `vec3` - Surface normal vector.
- **I**: `vec3` - Incident vector.
- **Nref**: `vec3` - Reference normal vector.


**`floor( x ) : Node`** — Rounds `x` down to the nearest integer.

- **x**: `Node | number` - Input value or node.


**`fract( x ) : Node`** — Computes the fractional part of `x` (`x - floor(x)`).

- **x**: `Node | number` - Input value or node.


**`fwidth( p ) : Node`** — Computes the sum of absolute partial derivatives `|dFdx(p)| + |dFdy(p)|`.

- **p**: `Node` - Input expression node.


**`inverseSqrt( x ) : Node`** — Computes the reciprocal of the square root `1 / sqrt(x)`.

- **x**: `Node | number` - Input value or node.


**`length( x ) : float`** — Computes the Euclidean length of vector `x`.

- **x**: `Node` - Vector node.


**`lengthSq( x ) : float`** — Computes the squared length of vector `x` (`dot(x, x)`).

- **x**: `Node` - Vector node.


**`log( x ) : Node`** — Computes the natural logarithm ln(`x`).

- **x**: `Node | number` - Input value or node.


**`log2( x ) : Node`** — Computes the base-2 logarithm log₂(`x`).

- **x**: `Node | number` - Input value or node.


**`max( a, b ) : Node`** — Returns the greater of two values.

- **a**: `Node | number` - First value or node.
- **b**: `Node | number` - Second value or node.


**`min( a, b ) : Node`** — Returns the lesser of two values.

- **a**: `Node | number` - First value or node.
- **b**: `Node | number` - Second value or node.


**`mix( a, b, t ) : Node`** — Linearly interpolates between `a` and `b`.

- **a**: `Node | number` - Start value or node (returned when `t = 0`).
- **b**: `Node | number` - End value or node (returned when `t = 1`).
- **t**: `Node | number` - Interpolation factor between `0` and `1`.


**`negate( x ) : Node`** — Negates the value of `x` (`-x`).

- **x**: `Node | number` - Input value or node.


**`normalize( x ) : Node`** — Computes the unit vector in the same direction as vector `x`.

- **x**: `Node` - Vector node.


**`oneMinus( x ) : Node`** — Computes `1 - x`.

- **x**: `Node | number` - Input value or node.


**`pow( x, y ) : Node`** — Computes `x` raised to power `y` (`x^y`).

- **x**: `Node | number` - Base value or node.
- **y**: `Node | number` - Exponent value or node.


**`pow2( x ) : Node`** — Computes the square of `x` (`x * x`).

- **x**: `Node | number` - Input value or node.


**`pow3( x ) : Node`** — Computes the cube of `x` (`x * x * x`).

- **x**: `Node | number` - Input value or node.


**`pow4( x ) : Node`** — Computes the fourth power of `x`.

- **x**: `Node | number` - Input value or node.


**`radians( degrees ) : Node`** — Converts an angle from degrees to radians.

- **degrees**: `Node | number` - Angle in degrees.


**`reciprocal( x ) : Node`** — Computes the reciprocal `1 / x`.

- **x**: `Node | number` - Input value or node.


**`reflect( I, N ) : vec3`** — Computes the reflection direction for an incident vector.

- **I**: `vec3` - Incident vector pointing towards the surface.
- **N**: `vec3` - Normalized surface normal vector.


**`refract( I, N, eta ) : vec3`** — Computes the refraction direction for an incident vector.

- **I**: `vec3` - Incident vector pointing towards the surface.
- **N**: `vec3` - Normalized surface normal vector.
- **eta**: `float | number` - Ratio of indices of refraction.


**`round( x ) : Node`** — Rounds `x` to the nearest integer.

- **x**: `Node | number` - Input value or node.


**`saturate( x ) : Node`** — Constrains `x` to range `[0, 1]`.

- **x**: `Node | number` - Input value or node.


**`sign( x ) : Node`** — Extracts the sign of `x` (`-1.0`, `0.0`, or `1.0`).

- **x**: `Node | number` - Input value or node.


**`sin( x ) : Node`** — Computes the sine of `x`.

- **x**: `Node | number` - Angle in radians.


**`smoothstep( low, high, x ) : Node`** — Performs smooth Hermite interpolation between `low` and `high` edges.

- **low**: `Node | number` - Lower edge threshold.
- **high**: `Node | number` - Upper edge threshold.
- **x**: `Node | number` - Source value to evaluate.


**`sqrt( x ) : Node`** — Computes the square root of `x`.

- **x**: `Node | number` - Input value or node.


**`step( edge, x ) : Node`** — Generates a step function, returning `0.0` if `x < edge`, else `1.0`.

- **edge**: `Node | number` - Threshold edge.
- **x**: `Node | number` - Source value.


**`tan( x ) : Node`** — Computes the tangent of `x`.

- **x**: `Node | number` - Angle in radians.


**`transformDirection( dir, matrix ) : vec3`** — Transforms direction vector `dir` by `matrix` and normalizes the result.

- **dir**: `vec3` - Direction vector node.
- **matrix**: `mat4` - Transformation matrix node.


**`transformNormalByViewMatrix( normal, viewMatrix? ) : vec3`** — Transforms a normal vector from world space to view space and normalizes the result.

- **normal**: `vec3` - World-space normal vector.
- **viewMatrix**: `mat4` - (Optional) View matrix node. Defaults to camera view matrix.


**`transformNormalByInverseViewMatrix( normal, viewMatrix? ) : vec3`** — Transforms a normal vector from view space to world space and normalizes the result.

- **normal**: `vec3` - View-space normal vector.
- **viewMatrix**: `mat4` - (Optional) View matrix node. Defaults to camera view matrix.


**`trunc( x ) : Node`** — Truncates `x` towards zero, removing its fractional part.

- **x**: `Node | number` - Input value or node.


> Important: Method Chaining Exceptions: In TSL method chaining `node.method(...)`, functions that accept interpolation or comparison factors use the calling node as the **last parameter** (the evaluation factor or source value):

**`t.mix( a, b ) : Node`** — Method chaining form of `mix( a, b, t )`. Calling node `t` is the interpolation factor (0 to 1).

- **a**: `Node` - Start value node (returned when `t = 0`).
- **b**: `Node` - End value node (returned when `t = 1`).


**`x.smoothstep( low, high ) : Node`** — Method chaining form of `smoothstep( low, high, x )`. Calling node `x` is the source value evaluated between `low` and `high`.

- **low**: `Node` - Lower edge threshold.
- **high**: `Node` - Upper edge threshold.


**`x.step( edge ) : Node`** — Method chaining form of `step( edge, x )`. Calling node `x` is the source value compared against `edge`.

- **edge**: `Node` - Threshold edge node.


```tsl
import 'scenes/shaderball';
import { abs, float } from 'three/tsl';

const value = float( - 1 );

// It's possible to use `value.abs()` too.
const positiveValue = abs( value ); // output: 1

model.material.colorNode = positiveValue;
```


## Function

It is possible to use classic JS functions or a `Fn()` interface. The main difference is that `Fn()` creates a controllable environment, allowing the use of **stack** where you can use **assign** and **conditional**, while the classic function only allows inline approaches.

```js
// tsl function
export const oscSine = Fn( ( [ t = time ] ) => {

	return t.add( 0.75 ).mul( Math.PI * 2 ).sin().mul( 0.5 ).add( 0.5 );

} );

// inline function
export const oscSineInline = ( t = time ) => t.add( 0.75 ).mul( Math.PI * 2 ).sin().mul( 0.5 ).add( 0.5 );
```
> Note: Both above can be called with `oscSine( value )` or `oscSineInline( value )`.

**Playground example:** oscSine example (`oscSine`)

### Parameters as an Object

TSL allows passing parameters as an object, which is useful in functions with many optional arguments.

Passing parameters as an object also allows traditional positional arguments as an array, enabling flexible usage styles:

```js
const col = Fn( ( { r, g, b } ) => {

	return vec3( r, g, b );

} );

// Any of the options below will return a green color:

material.colorNode = col( 0, 1, 0 ); // option 1 (positional)
material.colorNode = col( { r: 0, g: 1, b: 0 } ); // option 2 (named object)
```

If you want to export a function compatible with **tree shaking**, remember to annotate with `/*@__PURE__*/`:

```js
export const oscSawtooth = /*@__PURE__*/ Fn( ( [ timer = time ] ) => timer.fract() );
```

In a TSL `Fn()`, the `NodeBuilder` instance is automatically passed as the last parameter (or the first if no custom arguments are defined). Through `NodeBuilder`, you can inspect the current compilation context and access scene objects such as **material**, **geometry**, **object**, **camera**, etc.

**Playground example:** Accessing Material example (`accessingMaterial`)

**Sorgente playground (`oscSine`)**

```js
import 'scenes/shaderball';
import { Fn, time } from 'three/tsl';

// Define a custom TSL Fn to animate the color
const oscSine = Fn( ( { t = time } ) => {

	return t.add( 0.75 ).mul( Math.PI * 2 ).sin().mul( 0.5 ).add( 0.5 );

} );

// Assign it to the red component of the material color
model.material.colorNode = oscSine();
```

**Sorgente playground (`accessingMaterial`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { Fn, color } from 'three/tsl';

// Store color
model.material.userData.customColor = new THREE.Color( 0x0066ff );

// Retrieve the color from builder
const getMaterialColor = Fn( ( { material } ) => {

	if ( material.userData.customColor !== undefined ) {

		return color( material.userData.customColor );

	}

	return color( 0 );

} );

// Assign color
model.material.colorNode = getMaterialColor();
```

### Function as Parameter

Functions in TSL can accept other functions or callbacks as parameters. This allows designing higher-order shader functions that delegate specific evaluations (such as sampling height maps, applying custom math transformations, or evaluating procedural channels) to the caller.

**Playground example:** Function as Parameter example (`bumpMapFunctionExample`)

```js
const sample = ( sampleUV = uv() ) => texture( map, sampleUV ).r;

material.normalNode = customBumpMap( sample, 3.0 );
```

**Sorgente playground (`bumpMapFunctionExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { float, vec2, uv, normalView, positionView, faceDirection, texture, color } from 'three/tsl';

// Load texture map for bump height sampling and configure repeat wrapping
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
map.wrapS = THREE.RepeatWrapping;
map.wrapT = THREE.RepeatWrapping;

// Recreated custom bumpMap function accepting a height sampler function, scale, and optional uv parameter
const customBumpMap = ( sampleHeightFn, bumpScale = float( 1.0 ), bumpUV = uv() ) => {

	const Hll = float( sampleHeightFn( bumpUV ) );

	// Calculate forward height derivatives using screen-space UV derivatives
	const dHdx = float( sampleHeightFn( bumpUV.add( bumpUV.dFdx() ) ) ).sub( Hll ).mul( bumpScale );
	const dHdy = float( sampleHeightFn( bumpUV.add( bumpUV.dFdy() ) ) ).sub( Hll ).mul( bumpScale );
	const dHdxy = vec2( dHdx, dHdy );

	// Calculate perturbed surface normal vector
	const vSigmaX = positionView.dFdx().normalize();
	const vSigmaY = positionView.dFdy().normalize();
	const vN = normalView;

	const R1 = vSigmaY.cross( vN );
	const R2 = vN.cross( vSigmaX );

	const fDet = vSigmaX.dot( R1 ).mul( faceDirection );
	const vGrad = fDet.sign().mul( dHdxy.x.mul( R1 ).add( dHdxy.y.mul( R2 ) ) );

	return fDet.abs().mul( vN ).sub( vGrad ).normalize();

};

// Height sampling function evaluating the red channel (.r) of the texture
const sample = ( sampleUV = uv() ) => texture( map, sampleUV ).r;

// Apply custom bump map with custom UV scaling directly passed to bumpMap
model.material.normalNode = customBumpMap( sample, 3.0, uv().mul( 3 ) );

// Set base material color
model.material.colorNode = color( 0x3b82f6 );
```

### Layout

A **Layout** defines the signature of a TSL function, specifying its parameter types and return type:

- **No-Layout (Default)**:
  - Generates inlined shader code directly into the execution stack.
  - Allows the function to adapt to contextual inputs, return multi-property JavaScript objects, or execute dynamic node graphs per material.

- **Layout**:
  - Generates an equivalent native function based on the `NodeBuilder` target backend (e.g. WGSL or GLSL).
  - Compiled once into the shader program and efficiently reused across materials via a persistent cache.
  - The function body must depend only on its explicit inputs and constants, not on uniforms or material context, since the generated function is shared across shaders.
  - Parameters can have default values. Missing inputs are completed with the defaults at the call site, so values like `uv()` are evaluated where the function is called.

**Playground example:** Layout example (`layoutExample`)

```js
// No-Layout (Default): Inlined with assignments
const clampColor = Fn( ( { val } ) => {

	const result = float( val );

	If( val.greaterThan( 1.0 ), () => {

		result.assign( 1.0 );

	} );

	return result;

} );

// Layout: Native GPU function with signature and return
const clampColorLayout = Fn( ( { val } ) => {

	If( val.greaterThan( 1.0 ), () => {

		return 1.0;

	} );

	return val;

}, { val: 'float', return: 'float' } );

// Layout with default parameters: `scaleUV()` calls the native function with ( 2.0, uv )
const scaleUV = Fn( ( [ scale = float( 2 ), coord = uv() ] ) => {

	return coord.mul( scale );

}, { scale: 'float', coord: 'vec2', return: 'vec2' } );
```

> AI: Prefer the compact layout object `Fn( fn, { a: 'float', return: 'vec3' } )` over the verbose `.setLayout( { name, type, inputs } )` form. Since r187, layout functions support default parameters. The defaults are resolved once per function and shared by all calls, so a default that must be evaluated per build should be a node like `Fn( ... ).once()().toVar( name )` (e.g. `workingLuminanceCoefficients`). If a default depends on another parameter, the call is expanded inline instead of generating a native function.

**Sorgente playground (`layoutExample`)**

```js
import 'scenes/shaderball';
import { Fn, color, vec3, time, uv, If } from 'three/tsl';

// 1. No-Layout (Default): inlined function using assignments across branches
const getThresholdColor = Fn( ( { baseColor, threshold } ) => {

	const result = vec3( baseColor );

	If( uv().y.greaterThan( threshold ), () => {

		result.assign( color( 0x00aaff ) );

	} );

	return result;

} );

// 2. Layout: native GPU function with typed signature compiled and cached globally
const getThresholdColorLayout = Fn( ( { baseColor, threshold, uv } ) => {

	const result = vec3( baseColor );

	If( uv.y.greaterThan( threshold ), () => {

		result.assign( color( 0x00aaff ) );

	} );

	return result;

}, { baseColor: 'vec3', threshold: 'float', uv: 'vec2', return: 'vec3' } );

const threshold = time.sin().mul( 0.5 ).add( 0.5 );

// Use the default No-Layout function
model.material.colorNode = getThresholdColor( { baseColor: color( 0xff3366 ), threshold } );
// model.material.colorNode = getThresholdColorLayout( { baseColor: color( 0xff3366 ), threshold, uv: uv() } );
```

### Closure

TSL functions support JavaScript closures. A function defined with `Fn()` can contain a nested `Fn()` inside its body. The inner `Fn()` captures variables, constants, and parameters defined in the outer `Fn()` scope, allowing modular and reusable sub-functions within TSL shader graphs.

**Playground example:** Closure example (`closureExample`)

```js
const createChecker = Fn( ( [ scale ] ) => {

	const tintColor = vec3( 0.1, 0.6, 1.0 );
	const computeChecker = Fn( ( [ customUV ] ) => checker( customUV ).mul( tintColor ) );

	return computeChecker( uv().mul( scale ) );

} );
```

> Note: Although closures are allowed, they are not always recommended because inner functions create new instances that cannot be efficiently reused in the shader cache.

**Sorgente playground (`closureExample`)**

```js
import 'scenes/shaderball';
import { Fn, vec3, uv, checker } from 'three/tsl';

// Outer TSL Fn accepting a scale parameter
const createChecker = Fn( ( [ scale ] ) => {

	const tintColor = vec3( 0.1, 0.6, 1.0 );

	// Inner TSL Fn nested inside outer Fn (capturing outer parameter 'scale' and variable 'tintColor')
	const computeChecker = Fn( ( [ customUV ] ) => {

		return checker( customUV ).mul( tintColor );

	} );

	return computeChecker( uv().mul( scale ) );

} );

model.material.colorNode = createChecker( 8.0 );
```

#### Related
  - [Sub-Builds](12-context-flow.md#sub-builds)
  - [JavaScript Synergy](01-introduction.md#javascript-synergy)



## Assignments

TSL variables and parameters inside a custom function `Fn` can be updated dynamically using assignment methods:
**`.assign( value ) : Node`** — Assigns a value and returns the node.

- **value**: `Node | number`


**`.addAssign( value ) : Node`** — Adds a value and assigns the result.

- **value**: `Node | number`


**`.subAssign( value ) : Node`** — Subtracts a value and assigns the result.

- **value**: `Node | number`


**`.mulAssign( value ) : Node`** — Multiplies a value and assigns the result.

- **value**: `Node | number`


**`.divAssign( value ) : Node`** — Divides a value and assigns the result.

- **value**: `Node | number`


**`.modAssign( value ) : Node`** — Computes the remainder and assigns the result.

- **value**: `Node | number`


**`.bitAndAssign( value ) : Node`** — Performs bitwise AND and assigns the result.

- **value**: `Node | number`


**`.bitOrAssign( value ) : Node`** — Performs bitwise OR and assigns the result.

- **value**: `Node | number`


**`.bitXorAssign( value ) : Node`** — Performs bitwise XOR and assigns the result.

- **value**: `Node | number`


**`.shiftLeftAssign( value ) : Node`** — Shifts left and assigns the result.

- **value**: `Node | number`


**`.shiftRightAssign( value ) : Node`** — Shifts right and assigns the result.

- **value**: `Node | number`


```tsl
import 'scenes/shaderball';
import { Fn, vec3 } from 'three/tsl';

// A TSL Fn where arguments act as mutable variables
const modifyColor = Fn( ( [ color ] ) => {

	// Add blue to the incoming color node directly
	color.addAssign( vec3( 0.0, 0.0, 1.0 ) );

	return color;

} );

const baseColor = vec3( 0.0, 1.0, 0.0 ); // Green

model.material.colorNode = modifyColor( baseColor ); // Becomes Cyan
```


## Variables

TSL allows creating explicit shader variables and constants to store intermediate calculation results, assist in debugging, or optimize shader graphs manually.

### Chainable Methods

**`.toVar( name? )`**

- **name**: `string` - (Optional) Name of the variable in the shader. Defaults to `null`.


**`.toConst( name? )`**

- **name**: `string` - (Optional) Name of the constant in the shader. Defaults to `null`.


### Var and Const

Direct functions create variables or constants explicitly by taking a TSL node as their first argument.

> Note: Notice here `Var` and `Const` are capitalized.

**`Var( node, name? )`**

- **node**: `Node` - TSL node or expression to initialize the variable with.
- **name**: `string` - (Optional) Name of the variable in the shader. Defaults to `null`.


**Playground example:** Varying property example (`varyingPropertyExample`)

**`Const( node, name? )`**

- **node**: `Node` - TSL node or expression to initialize the constant with.
- **name**: `string` - (Optional) Name of the constant in the shader. Defaults to `null`.


The name is optional; if set to `null`, the node system will generate one automatically.

Creating a variable or constant can help optimize the shader graph manually or assist in debugging.

```tsl
import 'scenes/shaderball';
import * as THREE from 'three';
import { texture, uv } from 'three/tsl';

// Load texture
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
map.wrapS = THREE.RepeatWrapping;
map.wrapT = THREE.RepeatWrapping;

// Create a variable in TSL
// .debug() will show the node in the console
const uvScaled = uv().mul( 5 ).toVar( 'myVar' ).debug();

// Sample the texture using the scaled UV variable
model.material.colorNode = texture( map, uvScaled );
```

> IA: When the `NodeBuilder` encounters issues generating the optimal shader structure or variable optimizations, `.toVar()` can help by explicitly declaring a variable in the shader scope rather than relying on automatic generation. While not recommended for common use (since TSL manages variables automatically), it is an effective tool for debugging: you can assign a custom name like `.toVar( 'debugVal' )` and inspect the generated variable directly in the compiled WGSL / GLSL output.

> AI: `VarIntent()` and `.toVarIntent()` were removed in r187. Nodes are now their own variable intents: TSL declares a variable automatically when a node is reused or assigned, so remove these calls and use `.toVar()` only when an explicit variable is needed. For custom node extensions, `nodeProxyIntent()` and `nodeObjectIntent()` were replaced by `nodeProxyAssignable()` and `nodeObjectAssignable()`.


## Properties

Properties serve as reference nodes in the shader graph. They can be created and accessed at any point during shader construction to assign or retrieve values dynamically.

In addition to custom properties, TSL provides built-in material properties that represent internal variables evaluated across the lighting and material pipeline.

**Playground example:** Property example (`propertyExample`)

**`property( type, name?, placeholderNode? ) : PropertyNode`** — Declares a reference property node in the shader scope.

- **type**: `string` - TSL type name (e.g. `'float'`, `'vec3'`, `'vec4'`).
- **name**: `string` - (Optional) Name of the property in the shader. Defaults to `null`.
- **placeholderNode**: `Node` - (Optional) Default fallback value node. Defaults to `null`.


### Varying Property

The `varyingProperty()` function declares a varying property placeholder in the shader without initializing it immediately. This is useful when you need to write to the varying inside a custom TSL function.

**Playground example:** Varying property example (`varyingPropertyExample`)

**`varyingProperty( type, name?, placeholderNode? ) : PropertyNode`** — Declares a varying property placeholder for passing data from the vertex stage to the fragment stage.

- **type**: `string` - TSL type name (e.g. `'float'`, `'vec3'`, etc.).
- **name**: `string` - (Optional) Custom name for the varying variable. Defaults to `null`.
- **placeholderNode**: `Node` - (Optional) Default fallback value node. Defaults to `null`.


### Built-in Material Properties

TSL includes pre-defined property nodes representing values computed during the material evaluation:

**`output : vec4`** — Final evaluated color output of the fragment shader.


**`diffuseColor : vec4`** — Base diffuse (albedo) color and opacity.


**`roughness : float`** — Surface roughness factor.


**`metalness : float`** — Surface metalness factor.


**`emissive : vec3`** — Emissive radiance color.


**`specularColor : color`** — Specular reflection tint color.


**`clearcoat : float`** — Clearcoat layer intensity.


**`clearcoatRoughness : float`** — Clearcoat surface roughness.


**`sheen : vec3`** — Sheen color tint.


**`sheenRoughness : float`** — Sheen roughness.


**`iridescence : float`** — Iridescence intensity.


**`diffuseRoughness : float`** — Diffuse roughness of the EON (Energy-Preserving Oren-Nayar) diffuse BRDF.


**`transmission : float`** — Optical transmission (refraction) factor.


**`thickness : float`** — Volume thickness for subsurface scattering and transmission.


**`ior : float`** — Index of refraction.


**`ambientOcclusion : float`** — Ambient occlusion factor (defaults to `1.0`).


### Using Properties with MRT

Built-in material properties are particularly powerful when combined with [MRT](07-render-pipeline.md#mrt) (Multiple Render Targets). Because properties like `output`, `diffuseColor`, `roughness`, `metalness`, and `emissive` are computed during material lighting execution, they can be captured directly into G-Buffer texture attachments for deferred rendering, post-processing effects (such as SSAO, SSR, SSGI, and Bloom), or custom compositing passes:

```js
import { mrt, output, diffuseColor, roughness, metalness, normalView } from 'three/tsl';

// G-Buffer pass: route material properties into dedicated render target textures
scenePass.setMRT( mrt( {
	output: output,
	albedo: diffuseColor.rgb,
	normal: normalView,
	roughness: roughness,
	metalness: metalness
} ) );
```

See the [MRT](07-render-pipeline.md#mrt) page for a complete guide on configuring and reading multi-target render passes.

**Sorgente playground (`propertyExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { diffuseColor, grayscale } from 'three/tsl';

// 1. Load texture and set it on the material map
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
model.material.map = map;

// 2. Read diffuseColor property and convert it to grayscale on outputNode
model.material.outputNode = grayscale( diffuseColor );
```

**Sorgente playground (`varyingPropertyExample`)**

```js
import 'scenes/shaderball';
import { Fn, varyingProperty, positionLocal, vertexStage, time, vec3 } from 'three/tsl';

// Declare a varying property placeholder
const myVarying = varyingProperty( 'vec3', 'vCustomColor' );

const mainVertex = Fn( () => {

	// Animate/offset position in the vertex stage
	const offsetPosition = positionLocal.add( vec3( 0, time.sin().mul( 0.2 ), 0 ) );

	// Assign the animated position to our varying property
	myVarying.assign( offsetPosition );

	return offsetPosition;

} );

// Link the vertex function to positionNode to execute it on the vertex stage
model.material.positionNode = vertexStage( mainVertex() );

// Read from the varying property in the fragment stage
model.material.colorNode = myVarying;
```


## Array

The `array()` function in TSL allows creating constant or dynamic value arrays; there are many ways to create arrays in TSL.

**`array( array, type? ) : Node`** — Creates an array node.

- **array**: `Array` - Array of initial values (e.g. `Color`, `Vector3`, numbers, etc.).
- **type**: `string` - (Optional) TSL type name (e.g. `'float'`, `'vec3'`, etc.).


To access the values you can use `a[ 1 ]` or `a.element( 1 )`. The difference is that `a[ 1 ]` only allows constant values, while `a.element( 1 )` allows the use of dynamic values such as `a.element( index )` where index is a node.

```js
const colors = array( [
	vec3( 1, 0, 0 ),
	vec3( 0, 1, 0 ),
	vec3( 0, 0, 1 )
] );

const greenColor = colors.element( 1 ); // vec3( 0, 1, 0 )
```

Define an array type explicitly:

```js
const a = array( [ 0, 1, 2 ], 'uint' );
const value = a.element( 1 ); // 1u
```

Array fixed size:

```js
const a = array( 'vec3', 2 ); // [ vec3( 0, 0, 0 ), vec3( 0, 0, 0 ) ]
```

Fill an array with a default value:

```js
const a = vec3( 0, 0, 1 ).toArray( 2 ); // [ vec3( 0, 0, 1 ), vec3( 0, 0, 1 ) ]
```

```tsl
import 'scenes/shaderball';
import { array, vec3, int, time } from 'three/tsl';

// Define a constant array of colors in TSL
const colors = array( [
	vec3( 1, 0, 0 ), // Red
	vec3( 0, 1, 0 ), // Green
	vec3( 0, 0, 1 ) // Blue
] );

// Dynamically cycle the index from 0 to 2 using time
const index = int( time.mul( 1.5 ).mod( 3 ) );

// Select the color from the array
const activeColor = colors.element( index );

model.material.colorNode = activeColor;
```


## Struct

Structs allow you to create custom data types with multiple members. They can be used to organize related data in shaders, define structures for attributes and uniforms.

**`struct( membersLayout, name? ) : Function`** — Creates a struct type with the specified member layout.

- **membersLayout**: `object` - An object defining the fields and their type strings (e.g., `{ min: 'vec3', max: 'vec3' }`). Members can also be declared as objects to enable WebGPU atomic operations (e.g., `{ x: { type: 'int', atomic: true } }`).
- **name**: `string` - (Optional) The name of the struct type in the generated WGSL/GLSL shader source code. Defaults to `null`.


**`outputStruct( ...members ) : Node`** — Creates an output struct node for returning multiple values.

- **members**: `...Node` - The nodes to return as members of the output structure (commonly used in MRT).


Example:

```js
import { struct, vec3 } from 'three/tsl';

// Define a custom struct
const BoundingBox = struct( { min: 'vec3', max: 'vec3' } );

// Create a new instance of the struct
const bb = BoundingBox( vec3( 0 ), vec3( 1 ) ); // style 1
const bb2 = BoundingBox( { min: vec3( 0 ), max: vec3( 1 ) } ); // style 2

// Access the struct members
const min = bb.get( 'min' );

// Assign a new value to a member
min.assign( vec3( - 1, - 1, - 1 ) );

// Define a custom struct with atomic fields
const Cell = struct( {
	x: { type: 'int', atomic: true },
	y: { type: 'int', atomic: true },
	mass: { type: 'int', atomic: true }
} );
```

**Playground example:** Struct Showcase (`structExample`)

**Sorgente playground (`structExample`)**

```js
import 'scenes/shaderball';
import { struct, vec3 } from 'three/tsl';

// Define a custom struct type
const CustomColor = struct( { r: 'float', g: 'float', b: 'float' } );

// Instantiate the struct
const myColor = CustomColor( 0.1, 0.5, 0.9 );

// Retrieve the components and construct a vec3 color node
const finalColor = vec3( myColor.get( 'r' ), myColor.get( 'g' ), myColor.get( 'b' ) );

model.material.colorNode = finalColor;
```


## Control Flow

### If-Else

TSL's `If` builds dynamic conditional branches that execute directly on the GPU (per-vertex or per-pixel). This differs from standard JavaScript `if` statements, which only run once on the CPU during the shader construction phase.

> Important: TSL conditionals must be defined inside a TSL function `Fn()` because they rely on the function's execution stack to build conditional shader branches.

> Note: Notice here `If`, `ElseIf`, `Else` are capitalized.

```js
If( conditional, () => {

	// Do something...

} ).ElseIf( conditional, () => {

	// Do something else...

} ).Else( () => {

	// Do something else...

} );
```

```tsl
import 'scenes/shaderball';
import { Fn, float, color, vec3, time, positionLocal, If } from 'three/tsl';

const limitPosition = Fn( ( { position } ) => {

	const limit = float( time.sin().abs() );
	const result = vec3( position );

	If( result.y.greaterThan( limit ), () => {

		result.y = limit;

	} ).ElseIf( result.y.lessThan( limit.negate() ), () => {

		result.y = limit.negate();

	} );

	return result;

} );

model.material.colorNode = color( 0x1e90ff );
model.material.positionNode = limitPosition( positionLocal );
```


### Switch-Case

A Switch-Case statement is an alternative way to express conditional logic compared to [If-Else](#if-else).

> Important: TSL conditionals must be defined inside a TSL function `Fn()` because they rely on the function's execution stack to build conditional shader branches.

> Note: Notice here `Switch`, `Case` and `Default` are capitalized.

```js
const col = color();

Switch( selector )
	.Case( 0, () => {

		col.assign( color( 1, 0, 0 ) );

	} ).Case( 1, () => {

		col.assign( color( 0, 1, 0 ) );

	} ).Case( 2, 3, () => {

		col.assign( color( 0, 0, 1 ) );

	} ).Default( () => {

		col.assign( color( 1, 1, 1 ) );

	} );
```

Notice that there are some rules when using this syntax which differentiate TSL from JavaScript:

- There is no fallthrough support. So each `Case()` statement has an implicit break.
- A `Case()` statement can hold multiple values (selectors) for testing.

```tsl
import 'scenes/shaderball';
import { Fn, color, time, int, Switch } from 'three/tsl';

const selectColor = Fn( () => {

	const col = color();

	// Cycle selector 0, 1, 2, 3 based on elapsed time
	const selector = int( time.mul( 1.5 ).mod( 4 ) );

	Switch( selector )
		.Case( 0, () => {

			col.assign( color( 1, 0, 0 ) ); // Red

		} )
		.Case( 1, () => {

			col.assign( color( 0, 1, 0 ) ); // Green

		} )
		.Case( 2, 3, () => {

			col.assign( color( 0, 0, 1 ) ); // Blue

		} )
		.Default( () => {

			col.assign( color( 1, 1, 1 ) ); // White

		} );

	return col;

} );

model.material.colorNode = selectColor();
```


### Ternary

Different from [If-Else](#if-else), a ternary conditional will return a value and can be used outside of `Fn()`.

**Playground example:** Ternary Example (`ternaryExample`)

**`select( conditionNode, trueNode, falseNode )`**

- **conditionNode**: `Node` - TSL condition expression.
- **trueNode**: `Node` - Node or value returned if the condition is true.
- **falseNode**: `Node` - Node or value returned if the condition is false.


```js
const result = select( value.greaterThan( 1 ), 1.0, value );
```
> Note: Equivalent in JavaScript should be: `value > 1 ? 1.0 : value`

**Sorgente playground (`ternaryExample`)**

```js
import 'scenes/shaderball';
import { select, time, color } from 'three/tsl';

// Alternate color based on time.sin() being greater than 0
const isPositive = time.sin().greaterThan( 0.0 );
const chromaColor = select( isPositive, color( 0x3b82f6 ), color( 0x10b981 ) );

model.material.colorNode = chromaColor;
```


### Loop

This module offers a variety of ways to implement loops in TSL.

**Playground example:** Fractal Loop Example (`fractalExample`)

**`Loop( count/config, callback )`**

- **count/config**: `number | object` - Either the iteration count (e.g. `5`), or a configuration object (e.g. `{ start, end, type, condition, name }`).
- **callback**: `Function` - Loop body callback function, receiving index variables destructured (e.g. `( { i } ) => {}`).


In its basic form:

```js
Loop( count, ( { i } ) => {

} );
```

However, it is also possible to define start and end ranges, data types, and loop conditions:

```js
Loop( { start: int( 0 ), end: int( 10 ), type: 'int', condition: '<', name: 'i' }, ( { i } ) => {

} );
```

Nested loops can be defined in a compacted form:

```js
Loop( 10, 5, ( { i, j } ) => {

} );
```

Loops that should run backwards can be defined like so:

```js
Loop( { start: 10 }, () => {} );
```

It is possible to execute with boolean values, similar to the `while` syntax:

```js
const value = float( 0 );

Loop( value.lessThan( 10 ), () => {

	value.addAssign( 1 );

} );
```

The module also provides `Break()` and `Continue()` TSL expressions for loop control.

**Sorgente playground (`fractalExample`)**

```js
import 'scenes/empty';
import { Fn, float, Loop, screenUV, color, time, vec2, If, Break } from 'three/tsl';

const julia = Fn( () => {

	// Scale and center screen UV coordinates
	const z = screenUV.sub( 0.5 ).mul( 3.0 );

	// Animate the complex constant c over time
	const c = vec2( time.cos().mul( 0.3 ).sub( 0.7 ), time.sin().mul( 0.2 ).add( 0.27015 ) );
	const iterations = float( 0.0 );

	// Loop 32 times to calculate the fractal escape depth
	Loop( 32, ( { i } ) => {

		// Complex number square: z = z^2 + c
		const x = z.x.mul( z.x ).sub( z.y.mul( z.y ) );
		const y = z.x.mul( z.y ).mul( 2.0 );
		z.assign( vec2( x, y ).add( c ) );

		// Break early if the point escapes the threshold
		If( z.length().greaterThan( 2.0 ), () => {

			iterations.assign( i.toFloat() );
			Break();

		} );

	} );

	// Return normalized value based on loop iterations
	return iterations.div( 32.0 );

} );

const fractalVal = julia();

// Assign the procedural fractal directly to renderPipeline
renderPipeline.outputNode = fractalVal.mix( color( 0x050510 ), color( 0x3b82f6 ) ).add( fractalVal.pow( 2.0 ).mul( color( 0x10b981 ) ) );
```



## Shader Stages

### Vertex Stage and Varying

Functions and methods used to optimize computations by moving them to the vertex shader stage and passing them as interpolated variables to the fragment shader stage.

**Playground example:** Vertex stage example (`vertexStageExample`)
**Playground example:** Varying example (`varyingExample`)

### Vertex Stage

**`vertexStage( node )`**

- **node**: `Node` - TSL expression to compute on the vertex stage.


**`.toVertexStage()`** — Chainable method to convert any existing node or expression directly into a vertex-stage calculation.


The `vertexStage()` function forces a calculation to be performed in the vertex stage of the GPU pipeline, rather than in the fragment stage. This is useful for optimizing expensive operations by performing them per-vertex and interpolating the results.

Example:

```js
// Multiplication will be executed in vertex stage
const normalView = modelNormalMatrix.mul( normalLocal ).toVertexStage();

// Normalize will be computed in fragment stage
material.colorNode = normalView.normalize();
```

### Varying

Similarly to `vertexStage()`, `varying()` function forces a calculation to be performed in the vertex stage of the GPU pipeline, but it also declares a named varying variable.

**`varying( node, name? )`**

- **node**: `Node` - TSL expression to compute in the vertex stage and pass to the fragment stage.
- **name**: `string` - (Optional) Custom name for the varying variable. Defaults to `null`.


**`.toVarying( name? )`** — Chainable method to convert any existing node or expression directly into a varying variable.

- **name**: `string` - (Optional) Custom name for the varying variable. Defaults to `null`.


If `varying()` is added only to `material.positionNode`, it will only return a simple variable and a varying will not be created because `material.positionNode` is computed at the vertex stage.

**Sorgente playground (`vertexStageExample`)**

```js
import 'scenes/shaderball';
import { modelNormalMatrix, normalLocal } from 'three/tsl';

// Using .toVertexStage() chainable method syntax
const normalView = modelNormalMatrix.mul( normalLocal ).toVertexStage();

// Normalization is interpolated and computed in the fragment stage
model.material.colorNode = normalView.normalize();
```

**Sorgente playground (`varyingExample`)**

```js
import 'scenes/shaderball';
import { uv } from 'three/tsl';

// Using .toVarying() chainable method syntax
const myVaryingUv = uv().mul( 10.0 ).toVarying( 'vScaledUv' );

// Sample colors in the fragment shader using sine wave of the varying UV
model.material.colorNode = myVaryingUv.sin();
```

#### Related
  - [Properties](#properties)


### Compute Stage

The **Compute Stage** allows you to perform general-purpose parallel computations (GPGPU) directly on the GPU using compute shaders. This is useful for complex physics simulations, particle updates, procedural geometry deformations, and image processing.

GPU compute execution is structured into a hierarchy of execution units:
- **Grid / Dispatch**: The entire global execution grid containing all invocations.
- **Workgroups**: Local thread blocks (e.g. `[ 64 ]`, `[ 16, 16 ]`) executing concurrently with shared on-chip memory `workgroupArray()` and synchronization barriers `workgroupBarrier()`.
- **Subgroups (Warps / Wavefronts)**: Hardware SIMD execution units (e.g. 32 or 64 threads) that can share and reduce data directly via hardware wave intrinsics (`subgroupAdd()`, `subgroupBroadcast()`, `subgroupElect()`) without shared memory overhead.

**Playground example:** Particle example (`computeParticleSystem`)
**Playground example:** Compute geometry example (`computeGeometry`)
**Playground example:** Workgroup example (`computeWorkgroup`)

### Functions

**`compute( node, count, workgroupSize? ) : ComputeNode`** — Wraps a TSL function into a compute node with a specified total invocation count and workgroup dimensions.

- **node**: `Node` - TSL function containing the compute shader logic.
- **count**: `number` - Total number of invocations to dispatch.
- **workgroupSize**: `Array<number>` - (Optional) 1D, 2D, or 3D workgroup dimensions. Defaults to `[ 64 ]`.


**`.compute( count, workgroupSize? ) : ComputeNode`** — Chains a compute dispatch definition directly onto a TSL function call.

- **count**: `number` - Total number of invocations to dispatch.
- **workgroupSize**: `Array<number>` - (Optional) Workgroup thread dimensions. Defaults to `[ 64 ]`.


**`computeKernel( node, workgroupSize? ) : ComputeNode`** — Creates a compute kernel without an invocation count. The number of workgroups is passed at dispatch time with `renderer.compute( kernel, dispatchSize )`.

- **node**: `Node` - TSL function containing the compute shader logic.
- **workgroupSize**: `Array<number>` - (Optional) Workgroup thread dimensions. Defaults to `[ 64 ]`.


**`.computeKernel( workgroupSize? ) : ComputeNode`** — Chains a compute kernel definition directly onto a TSL function call.


```js
// Dispatch 8x8 workgroups of 16x16 threads
const kernel = computeFn().computeKernel( [ 16, 16 ] );

renderer.compute( kernel, [ 8, 8, 1 ] );
```

> AI: Since r187, `renderer.compute( node, dispatchSize )` throws an error if the node was created with `compute( count )`. Use `.compute( count )` and call `renderer.compute( node )` when the total invocation count is known, or use `.computeKernel( workgroupSize )` and pass the workgroup count (or an `IndirectStorageBufferAttribute`) as `dispatchSize`.

**`workgroupArray( type, count ) : Node`** — Allocates high-speed on-chip shared memory accessible by all invocations within the local workgroup.

- **type**: `string` - The data type of the buffer elements (e.g. `'float'`, `'vec3'`, `'vec4'`).
- **count**: `number` - Total number of elements in the workgroup buffer.


**`workgroupBarrier() : Node`** — Emits an execution and memory barrier ensuring all invocations in the workgroup reach this point before proceeding.



**`storageBarrier() : Node`** — Emits a memory barrier ensuring all pending storage buffer read and write operations are synchronized.



### Built-in Identifiers

**`instanceIndex : uint`** — Linearized 1D global invocation index across the entire compute dispatch.


**`globalId : uvec3`** — 3D coordinates of the current invocation within the global compute grid.


**`localId : uvec3`** — 3D coordinates of the current invocation within its local workgroup.


**`workgroupId : uvec3`** — 3D index of the workgroup the current invocation belongs to.


**`numWorkgroups : uvec3`** — Total number of dispatched workgroups along the X, Y, and Z dimensions.


**`subgroupSize : uint`** — Hardware size of the active subgroup (warp size, typically 32 or 64).


### Subgroup Functions (Wave Intrinsics)

**`subgroupElect() : bool`** — Returns true for the lowest active invocation ID in the subgroup, electing a single leader thread.


**`subgroupAdd( value ) : Node`** — Performs a parallel sum reduction across all active invocations in the subgroup.


**`subgroupInclusiveAdd( value ) : Node`** — Calculates a prefix sum scan inclusive of the current invocation's value.


**`subgroupExclusiveAdd( value ) : Node`** — Calculates a prefix sum scan exclusive of the current invocation's value.


**`subgroupMul( value ) : Node`** — Performs a parallel multiplication reduction across all active invocations in the subgroup.


**`subgroupMin( value ) : Node`** — Returns the minimum value across all active invocations in the subgroup.


**`subgroupMax( value ) : Node`** — Returns the maximum value across all active invocations in the subgroup.


**`subgroupAll( boolNode ) : bool`** — Returns true if the boolean predicate is true for all active invocations in the subgroup.


**`subgroupAny( boolNode ) : bool`** — Returns true if the boolean predicate is true for any active invocation in the subgroup.


**`subgroupBroadcast( value, id ) : Node`** — Broadcasts the value from invocation `id` to all invocations in the subgroup.


**`subgroupBroadcastFirst( value ) : Node`** — Broadcasts the value from the first active invocation in the subgroup.


**`subgroupShuffle( value, index ) : Node`** — Exchanges values between invocations in the subgroup at specified lane indices.


**`subgroupBallot( boolNode ) : uvec4`** — Returns a bitmask representing which active invocations satisfy the boolean condition.


**Sorgente playground (`computeGeometry`)**

```js
import 'scenes/empty';
import * as THREE from 'three';
import { Fn, storage, attributeArray, instanceIndex, time, vertexIndex } from 'three/tsl';

// 1. Create a Torus geometry
const geometry = new THREE.TorusGeometry( 1, 0.35, 64, 128 );
const count = geometry.attributes.position.count;

// 2. Create storage buffers for base and computed positions
const basePositions = storage( new THREE.StorageBufferAttribute( geometry.attributes.position.array, 3 ), 'vec3', count );
const currentPositions = attributeArray( count, 'vec3' );

// 3. Define a compute shader that deforms vertices over time
const computeWave = Fn( () => {

	const basePos = basePositions.element( instanceIndex );
	const currentPos = currentPositions.element( instanceIndex );

	// Calculate waving displacement based on vertex position and time
	const waveOffset = basePos.x.mul( 3.0 ).add( time.mul( 2.0 ) ).sin().mul( 0.15 );
	const displacedPos = basePos.add( basePos.normalize().mul( waveOffset ) );

	currentPos.assign( displacedPos );

	return currentPositions.element( vertexIndex );

} )().compute( count );

// 4. Create a node material and trigger compute execution before each render
const material = new THREE.MeshStandardNodeMaterial( { roughness: 0.3, metalness: 0.8 } );

material.positionNode = computeWave;

// Set dynamic colors based on computed positions
material.colorNode = computeWave.add( 0.5 );

// 5. Create the mesh and add it to the scene
const mesh = new THREE.Mesh( geometry, material );
mesh.position.set( 0, 1.2, 0 );
scene.add( mesh );
```

**Sorgente playground (`computeParticleSystem`)**

```js
import 'scenes/empty';
import * as THREE from 'three';
import { Fn, instancedArray, instanceIndex, time, OnBeforeMaterialUpdate, hash, If } from 'three/tsl';

const particleCount = 1024;

// 1. Declare Storage Buffers and Spawn Area Config
const area = { width: 7.0, height: 10.0, depth: 7.0 };

const positions = instancedArray( particleCount, 'vec3' );
const velocities = instancedArray( particleCount, 'vec3' );

// 2. Define the Initialization Compute Shader
const computeInit = Fn( () => {

	const pos = positions.element( instanceIndex );
	const vel = velocities.element( instanceIndex );

	// Stagger Y heights to distribute the starts
	pos.x = hash( instanceIndex ).sub( 0.5 ).mul( area.width );
	pos.y = hash( instanceIndex.add( 1.0 ) ).mul( area.height + 2.0 ).sub( 2.0 ); // Staggered height
	pos.z = hash( instanceIndex.add( 2.0 ) ).sub( 0.5 ).mul( area.depth );

	// Small downward starting velocity
	vel.x = hash( instanceIndex.add( 3.0 ) ).sub( 0.5 ).mul( 0.02 );
	vel.y = hash( instanceIndex.add( 4.0 ) ).mul( - 0.02 );
	vel.z = hash( instanceIndex.add( 5.0 ) ).sub( 0.5 ).mul( 0.02 );

} )().compute( particleCount );

// 3. Define the Update Compute Shader
const computeUpdate = Fn( () => {

	const pos = positions.element( instanceIndex );
	const vel = velocities.element( instanceIndex );

	// Apply gravity
	vel.y.subAssign( 0.002 );

	// Update position
	pos.addAssign( vel );

	// Floor collision (grid helper height in scenes/empty is -2)
	const floorLevel = - 2.0;
	If( pos.y.lessThan( floorLevel ), () => {

		pos.y = floorLevel;

		// Bounce with randomized damping (between 0.4 and 0.7)
		const bounceDamping = hash( instanceIndex.add( time ) ).mul( 0.3 ).add( 0.4 );
		vel.y = vel.y.negate().mul( bounceDamping );

		// Friction
		vel.x = vel.x.mul( 0.9 );
		vel.z = vel.z.mul( 0.9 );

		// Reset particle when it comes to rest on the floor to loop the animation
		If( vel.y.abs().lessThan( 0.02 ), () => {

			pos.x = hash( instanceIndex.add( time ) ).sub( 0.5 ).mul( area.width );
			pos.y = area.height; // Reset to the top spawn height
			pos.z = hash( instanceIndex.add( time.add( 1.0 ) ) ).sub( 0.5 ).mul( area.depth );

			vel.x = hash( instanceIndex.add( time.add( 2.0 ) ) ).sub( 0.5 ).mul( 0.02 );
			vel.y = hash( instanceIndex.add( time.add( 3.0 ) ) ).mul( - 0.02 ); // Falling start
			vel.z = hash( instanceIndex.add( time.add( 4.0 ) ) ).sub( 0.5 ).mul( 0.02 );

		} );

	} );

} )().compute( particleCount );

// 4. Create a sprite material and register automatic compute updates
const material = new THREE.SpriteNodeMaterial( {
	scaleNode: 0.12,
	colorNode: velocities.toAttribute().normalize().mul( 0.5 ).add( 0.5 )
} );

material.positionNode = Fn( () => {

	let initialized = false;

	OnBeforeMaterialUpdate( ( { renderer } ) => {

		if ( ! initialized ) {

			renderer.compute( computeInit );

			initialized = true;

		}

		renderer.compute( computeUpdate );

	} );

	return positions.element( instanceIndex );

} )();

// 5. Create sprite object and add to scene
const particles = new THREE.Sprite( material );
particles.count = particleCount;
particles.frustumCulled = false;
scene.add( particles );
```

**Sorgente playground (`computeWorkgroup`)**

```js
import 'scenes/plane';
import * as THREE from 'three';
import { Fn, workgroupArray, workgroupBarrier, localId, instanceIndex, uvec2, vec3, vec4, float, uint, time, texture, textureStore } from 'three/tsl';

// 1. Create a 2D grid (128x128) and Storage Texture displayed on a Plane
const width = 128, height = 128;
const storageTex = new THREE.StorageTexture( width, height );

// 2. Allocate 2D shared workgroup memory (16x16 = 256 threads per tile)
const workgroupSizeX = 16, workgroupSizeY = 16;
const sharedCache = workgroupArray( 'vec3', workgroupSizeX * workgroupSizeY );

// 3. Define compute shader with a cross-thread read hazard
const computeStep = Fn( () => {

	const posX = instanceIndex.mod( width );
	const posY = instanceIndex.div( width );
	const indexUV = uvec2( posX, posY );

	// Local 1D index within the 16x16 workgroup tile (0 to 255)
	const lid = localId.y.mul( workgroupSizeX ).add( localId.x );

	// Phase 1 (Write): Each thread writes a smooth wave color to shared memory
	const t = time.mul( 2.5 );
	const gx = float( posX ).div( float( width ) ).mul( 6.0 );
	const gy = float( posY ).div( float( height ) ).mul( 6.0 );

	const r = gx.add( t ).sin().mul( 0.5 ).add( 0.5 );
	const g = gy.add( t.mul( 0.7 ) ).sin().mul( 0.5 ).add( 0.5 );
	const b = gx.add( gy ).sub( t ).sin().mul( 0.5 ).add( 0.5 );

	sharedCache.element( lid ).assign( vec3( r, g, b ) );

	// Synchronization Barrier:
	// Ensures all 256 threads in the tile finish writing before any thread reads.
	// -> Try commenting out the barrier below to see severe tearing and tile corruption across the plane!
	workgroupBarrier();

	// Phase 2 (Cross-thread Read): Read the diagonally inverted lane in the tile
	const invertedLid = uint( ( workgroupSizeX * workgroupSizeY ) - 1 ).sub( lid );
	const finalColor = sharedCache.element( invertedLid );

	textureStore( storageTex, indexUV, vec4( finalColor, 1.0 ) ).toWriteOnly();

} )().compute( width * height, [ workgroupSizeX, workgroupSizeY ] );

// 4. Run compute step on every frame
export function update() {

	renderer.compute( computeStep );

}

// 5. Display the storage texture on the plane
plane.material.colorNode = texture( storageTex );
```

#### Related
- [Storage](03-inputs.md#storage)
- [Storage Texture](03-inputs.md#storage-texture)
- [Atomic](#atomic)



## Lifecycle

### Events

TSL nodes have active CPU-side lifecycles that can execute JavaScript callbacks at specific stages of the rendering pipeline.

Events allow you to synchronize GPU shader variables with CPU calculations, update uniforms per frame or per object, and orchestrate rendering states before or after objects, materials, and render pipelines execute.

Events are registered directly inside a TSL function `Fn()` using event functions (`OnFrameUpdate`, `OnMaterialUpdate`, `OnObjectUpdate`, etc.).

**Playground example:** Centralized Material Updates (`eventsExample`)

**`OnFrameUpdate( callback ) : EventNode`** — Executes a callback once per animation frame on the CPU.

- **callback**: `Function`


**`OnBeforeFrameUpdate( callback ) : EventNode`** — Executes a callback before frame node updates begin.

- **callback**: `Function`


**`OnMaterialUpdate( callback ) : EventNode`** — Executes a callback when the material is rendered.

- **callback**: `Function`


**`OnBeforeMaterialUpdate( callback ) : EventNode`** — Executes a callback before the material is updated.

- **callback**: `Function`


**`OnObjectUpdate( callback ) : EventNode`** — Executes a callback each time an individual object using the material is rendered.

- **callback**: `Function`


**`OnBeforeObjectUpdate( callback ) : EventNode`** — Executes a callback before each individual object is rendered.

- **callback**: `Function`


**`OnAfterObjectUpdate( callback ) : EventNode`** — Executes a callback after an individual object finishes rendering.

- **callback**: `Function`


**`OnBeforeRenderPipeline( callback ) : EventNode`** — Executes a callback before the post-processing render pipeline starts.

- **callback**: `Function`


**`OnAfterRenderPipeline( callback ) : EventNode`** — Executes a callback after the post-processing render pipeline completes.

- **callback**: `Function`


**Sorgente playground (`eventsExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { uniform, Fn, OnMaterialUpdate, sin, cos, positionLocal, normalView, positionViewDirection } from 'three/tsl';

// Define a self-contained TSL shader function with encapsulated uniforms and lifecycle events
const energySphere = Fn( () => {

	// Declare uniforms inside the function
	const baseColor = uniform( new THREE.Color() );
	const glowColor = uniform( new THREE.Color() );
	const waveParams = uniform( new THREE.Vector3() ); // ( frequency, animation phase, swirl )
	const glowIntensity = uniform( 0.0 );

	// Update all material uniforms simultaneously on the CPU in a single callback
	OnMaterialUpdate( ( { time } ) => {

		const t = time * 0.7;

		// 1. Dynamic harmonic palette cycling across HSL color space
		baseColor.value.setHSL( ( t * 0.05 + 0.55 ) % 1.0, 0.9, 0.35 );
		glowColor.value.setHSL( ( t * 0.08 + 0.12 ) % 1.0, 1.0, 0.65 );

		// 2. Synchronize spatial frequency, animation phase, and ripple curvature
		waveParams.value.set(
			Math.sin( t * 1.3 ) * 3.0 + 9.0, // frequency
			t * 2.5, // phase
			Math.cos( t * 0.8 ) * 0.5 + 1.0 // swirl
		);

		// 3. Compute pulsating energy burst intensity
		glowIntensity.value = Math.pow( Math.sin( t * 2.2 ) * 0.5 + 0.5, 3.0 ) * 2.5 + 0.5;

	} );

	// 3D coordinate warping for dynamic energy bands
	const p = positionLocal.mul( waveParams.x );
	const ripple = sin( p.y.mul( waveParams.z ).add( waveParams.y ) )
		.add( cos( p.x.mul( 0.8 ).add( p.z.mul( waveParams.z ) ) ) )
		.mul( 0.5 )
		.add( 0.5 );

	// Crisp energy contour rings
	const bands = sin( ripple.mul( 12.0 ) ).pow( 4.0 );

	// Dynamic Fresnel rim lighting
	const fresnel = normalView.dot( positionViewDirection ).oneMinus().pow( 3.0 );

	// Composite multi-layered iridescent energy shading
	const core = ripple.mix( baseColor, glowColor );
	const energyGlow = glowColor.mul( bands.mul( glowIntensity ).add( fresnel.mul( 2.0 ) ) );

	return core.add( energyGlow );

} );

// Apply the reactive event shader to the material
model.material.colorNode = energySphere();
model.material.roughness = 0.2;
model.material.metalness = 0.9;
```



## Atomic

Atomic operations in TSL allow performing synchronization-safe read-modify-write operations on GPU memory. In WebGPU, atomic operations are performed on elements of storage buffers or workgroup memory declared as atomic variables.

To create an atomic storage buffer in TSL, you declare a `storage()` node and chain the `.toAtomic()` method on it.

Example:

```js
import * as THREE from 'three';
import { storage, atomicAdd } from 'three/tsl';

// 1. Create a storage buffer attribute (e.g., 1 unsigned integer for a counter)
const counterAttr = new THREE.StorageBufferAttribute( new Uint32Array( [ 0 ] ), 1 );

// 2. Define the storage buffer in TSL and mark it as atomic
const counter = storage( counterAttr, 'uint', 1 ).toAtomic();

// 3. Perform an atomic add operation in your shader (increments the counter and returns the previous value)
const previousValue = atomicAdd( counter.element( 0 ), 1 );
```
