> Three.js r187 · [Fonte](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/tsl/content/Guide.md) · [Guida interattiva](https://threejs.org/tsl/)

# Accessors

- [Coordinate Spaces](#coordinate-spaces)
- [Position](#position)
- [Normal](#normal)
- [Tangent](#tangent)
- [Bitangent](#bitangent)
- [Camera](#camera)
- [Model](#model)
- [Screen](#screen)
- [Viewport](#viewport)

## Coordinate Spaces

TSL provides dedicated accessor nodes to query geometric properties — such as positions, normals, tangents, and bitangents — across each stage of the GPU transformation pipeline.

Understanding coordinate spaces is essential for procedural shading, lighting calculations, triplanar texturing, normal mapping, and view-dependent effects.

### MVP Pipeline (Model - View - Projection)

The standard rendering pipeline transforms vertex positions forward through **Model**, **View**, and **Projection** matrices:

```mermaid
flowchart LR
	Geom["<b>Geometry</b><br/><small><code>positionGeometry</code><br/>Raw Buffer</small>"]
	Local["<b>Local</b><br/><small><code>positionLocal</code><br/>Object Center<br/>Skinning & Morphing</small>"]
	World["<b>World</b><br/><small><code>positionWorld</code><br/>Global Scene</small>"]
	View["<b>View</b><br/><small><code>positionView</code><br/>Camera Eye</small>"]
	Clip["<b>Clip</b><br/><small><code>modelViewProjection</code><br/>Projected Clip</small>"]

	Geom --> Local
	Local --> World
	World --> View
	View --> Clip
```

### Coordinate Spaces Overview

| Space | Origin | Description & Use Cases |
| :--- | :--- | :--- |
| **Geometry** | Raw buffer | Raw, unmodified vertex attribute buffer before any CPU or GPU transformations. Ideal for rest-pose computations and base coordinate derivations. |
| **Local (Object)** | Mesh object | Object-space coordinates after applying GPU transformations (skeletal skinning, blend shapes, morph targets). Used for procedural textures that transform with the mesh. |
| **World** | Scene global | Global scene coordinates. Essential for scene lighting, shadow projections, world-space reflections, triplanar mapping, and cross-object interactions. |
| **View (Camera)** | Active camera eye position | Coordinates relative to the camera eye. Essential for Fresnel edge glow, view-dependent specular highlights, matcaps, and camera distance effects. |


## Position

Position nodes provide access to the coordinates of vertices or fragments at different transformation stages. In TSL, these values are mapped to specific [Coordinate Spaces](#coordinate-spaces) (Geometry, Local, World, or View) to allow precise control over vertex displacement, morphing, and view-dependent effects.

**Playground example:** Local vs World fSpace (`positionExample`)

**`positionGeometry : vec3`** — Position attribute of geometry.


**`positionLocal : vec3`** — Transformed local position.


**`positionWorld : vec3`** — Transformed world position.


**`positionWorldDirection : vec3`** — Normalized world direction.


**`positionView : vec3`** — View position.


**`positionViewDirection : vec3`** — Normalized view direction.


> Note: The transformed term reflects the modifications applied by processes such as **skinning**, **morphing**, and similar techniques.

**Sorgente playground (`positionExample`)**

```js
import 'scenes/shaderball';
import { positionLocal, positionWorld, Fn, float, fract, abs, fwidth, max, saturate, color } from 'three/tsl';

// Simple 3D grid generator
const grid = Fn( ( [ pos ] ) => {

	const scale = pos.mul( 8.0 );
	const g = fract( scale );
	const fw = fwidth( scale );
	const dist = abs( g.sub( 0.5 ) );
	const line = saturate( float( 0.05 ).sub( dist ).div( fw ).add( 0.5 ) );
	return max( line.x, line.y, line.z );

} );

// Split the model: Left side uses positionLocal, Right side uses positionWorld
const isRightSide = positionWorld.x.greaterThan( 0.0 );
const coords = isRightSide.select( positionWorld, positionLocal );

// Render the grid: the left side rotates, the right side stays static in space!
const gridLines = grid( coords );
const stripeColor = isRightSide.select( color( 0x06b6d4 ), color( 0xec4899 ) ); // Cyan (World) vs Pink (Local)

model.material.colorNode = gridLines.mix( color( 0x1f2937 ), stripeColor );
```


## Normal

Normal nodes provide access to surface direction vectors at different transformation stages. In TSL, these values are mapped to specific [Coordinate Spaces](#coordinate-spaces) (Geometry, Local, World, or View) to allow precise control over lighting, reflections, and normal mapping.

**Playground example:** X-Ray (`xrayExample`)
**Playground example:** Bump Map (`bumpMapExample`)

**`normalGeometry : vec3`** — Normal attribute of geometry.


**`normalLocal : vec3`** — Local variable for normal.


**`normalView : vec3`** — Normalized transformed view normal.


**`normalViewGeometry : vec3`** — Normalized view normal.


**`normalWorld : vec3`** — Normalized transformed world normal.


**`normalWorldGeometry : vec3`** — Normalized world normal.


> Note: The transformed term here also includes following the correct orientation of the face, so that the normals are inverted inside the geometry.

> AI: The deprecated `transformedNormalView`, `transformedNormalWorld` and `transformedClearcoatNormalView` nodes were removed in r187. Use `normalView`, `normalWorld` and `clearcoatNormalView` instead.

### Normal Mapping

Normal mapping functions return a perturbed view-space normal that can be assigned to `material.normalNode`:

**`normalMap( node, scaleNode? ) : vec3`** — Perturbs the surface normal using tangent-space normal map data.

- **node**: `vec3` - The normal map data, e.g. `texture( normalTex )`.
- **scaleNode**: `vec2` - (Optional) Controls the intensity of the effect. Defaults to `null`.


**`bumpMap( textureNode, scaleNode?, normalNode? ) : vec3`** — Perturbs the surface normal from height data using screen-space derivatives.

- **textureNode**: `float` - The height data, e.g. `texture( bumpTex ).r`. It must be texture-based, since the texture is sampled at offset UVs to compute the height derivatives.
- **scaleNode**: `float` - (Optional) Controls the intensity of the bump effect. Defaults to `1`.
- **normalNode**: `vec3` - (Optional) The view-space normal to perturb. Defaults to `normalView`.


```js
// Bump details on top of the geometry normal
material.normalNode = bumpMap( texture( bumpTex ).r, 2 );

// Layer bump details on top of a normal map
material.normalNode = bumpMap( texture( bumpTex ).r, 2, normalMap( texture( normalTex ) ) );
```

**Sorgente playground (`xrayExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { normalView, positionViewDirection, color } from 'three/tsl';

// Calculate X-ray factor (opaque at edges, transparent in the center)
const viewDot = normalView.dot( positionViewDirection ).clamp();
const xray = viewDot.oneMinus().pow( 2.0 );

// Assign glowing cyan color and map the X-ray factor to the opacity
model.material.colorNode = color( 0x00f3ff );
model.material.opacityNode = xray;
model.material.transparent = true;
model.material.side = THREE.DoubleSide;
```

**Sorgente playground (`bumpMapExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { texture, uv, normalMap, bumpMap, color, time } from 'three/tsl';

// Load the height and normal textures with repeat wrapping
const loader = new THREE.TextureLoader();

const bumpTex = loader.load( '../examples/textures/brick_bump.jpg' );
bumpTex.wrapS = bumpTex.wrapT = THREE.RepeatWrapping;

const normalTex = loader.load( '../examples/textures/waternormals.jpg' );
normalTex.wrapS = normalTex.wrapT = THREE.RepeatWrapping;

// 1. Animated water ripples from the normal map
const ripples = normalMap( texture( normalTex, uv().mul( 2 ).add( time.mul( 0.05 ) ) ) );

// 2. Layer brick bump details on top of the ripples using the normalNode parameter
const height = texture( bumpTex, uv().mul( 3 ) ).r;

model.material.normalNode = bumpMap( height, 2, ripples );
model.material.colorNode = color( 0xb45f3c );
model.material.roughness = 0.4;
```


## Tangent

Tangent nodes provide access to surface tangent vectors at different transformation stages. In TSL, these values are mapped to specific [Coordinate Spaces](#coordinate-spaces) (Geometry, Local, World, or View) to allow precise control over normal mapping, anisotropic reflections, and local coordinate orientation.

**Playground example:** Anisotropic Directional Glow (`tangentExample`)

**`tangentGeometry : vec4`** — Tangent attribute of geometry.


**`tangentLocal : vec3`** — Local variable for tangent.


**`tangentView : vec3`** — Normalized transformed view tangent.


**`tangentWorld : vec3`** — Normalized transformed world tangent.


**Sorgente playground (`tangentExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { tangentView, positionViewDirection, color } from 'three/tsl';

// Calculate alignment between view-space tangents and view direction
const alignment = tangentView.dot( positionViewDirection ).abs();
const edgeGlow = alignment.pow( 4.0 ); // Concentrated highlight on the left and right edges

// Mix a dark background with a glowing neon purple directional highlight
model.material = new THREE.NodeMaterial();
model.material.colorNode = edgeGlow.mix( color( 0x070c1b ), color( 0xbd00ff ) );
```


## Bitangent

Bitangent nodes provide access to surface bitangent vectors at different transformation stages. In TSL, these values are mapped to specific [Coordinate Spaces](#coordinate-spaces) (Geometry, Local, World, or View). Together with normals and tangents, they complete the three-dimensional local coordinate basis (TBN) at the surface of the geometry.

**Playground example:** Vertical Anisotropic Glow (`bitangentExample`)

**`bitangentGeometry : vec3`** — Normalized bitangent in geometry space.


**`bitangentLocal : vec3`** — Normalized bitangent in local space.


**`bitangentView : vec3`** — Normalized transformed bitangent in view space.


**`bitangentWorld : vec3`** — Normalized transformed bitangent in world space.


**Sorgente playground (`bitangentExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { bitangentView, positionViewDirection, color } from 'three/tsl';

// Calculate alignment between view-space bitangents and view direction
const alignment = bitangentView.dot( positionViewDirection ).abs();
const edgeGlow = alignment.pow( 4.0 ); // Concentrated highlight on the top and bottom edges

// Mix a dark background with a glowing warm gold directional highlight
model.material = new THREE.NodeMaterial();
model.material.colorNode = edgeGlow.mix( color( 0x0a0603 ), color( 0xffaa00 ) );
```


## Camera

Camera nodes provide access to the active camera's parameters, transformation matrices, and spatial orientation properties. These are crucial for depth-based calculations, projection transformations, and screen-space coordinates.

**Playground example:** Dithering Dissolve (`cameraExample`)

**`cameraNear : float`** — Near plane distance of the camera.


**`cameraFar : float`** — Far plane distance of the camera.


**`cameraProjectionMatrix : mat4`** — Projection matrix of the camera.


**`cameraProjectionMatrixInverse : mat4`** — Inverse projection matrix of the camera.


**`cameraViewMatrix : mat4`** — View matrix of the camera.


**`cameraWorldMatrix : mat4`** — World matrix of the camera.


**`cameraNormalMatrix : mat3`** — Normal matrix of the camera.


**`cameraPosition : vec3`** — World position of the camera.


**Sorgente playground (`cameraExample`)**

```js
import 'scenes/shaderball';
import { cameraPosition, positionWorld, viewportCoordinate, color, float } from 'three/tsl';

// 1. Calculate the distance from the camera to the surface
const distanceToCamera = cameraPosition.distance( positionWorld );

// 2. Define a dissolve threshold that increases (from 0 to 1) as the camera gets closer
// It starts dissolving at 5.0 units away, and is completely dissolved at 1.5 units.
const dissolveStart = float( 5.0 );
const dissolveEnd = float( 1.5 );
const threshold = dissolveStart.sub( distanceToCamera ).div( dissolveStart.sub( dissolveEnd ) ).clamp( 0.0, 1.0 );

// 3. Generate a screen-space pseudo-random dither threshold based on pixel coordinates
const pixelCoords = viewportCoordinate.floor();
const ditherVal = pixelCoords.x.mul( 12.9898 ).add( pixelCoords.y.mul( 78.233 ) ).sin().mul( 43758.5453 ).fract();

// 4. Assign the dither comparison as the material's maskNode (true to keep, false to discard)
model.material.maskNode = ditherVal.greaterThanEqual( threshold );

// Set a glowing orange color
model.material.colorNode = color( 0xff5500 );
```


## Model

Model nodes provide access to the object's transformation matrices, scale, position, and orientation properties. These are crucial for converting coordinates from local to world space, and adjusting material properties dynamically based on the object's physical transform in the scene.

**Playground example:** Pulsing Energy Ripples (`modelExample`)

**`modelDirection : vec3`** — Direction of the model.


**`modelViewMatrix : mat4`** — View-space matrix of the model.


**`modelNormalMatrix : mat3`** — View-space matrix of the model.


**`modelWorldMatrix : mat4`** — World-space matrix of the model.


**`modelPosition : vec3`** — Position of the model.


**`modelScale : vec3`** — Scale of the model.


**`modelViewPosition : vec3`** — View-space position of the model.


**`modelWorldMatrixInverse : mat4`** — Inverse world matrix of the model.


**`highpModelViewMatrix : mat4`** — View-space matrix of the model computed on CPU using 64-bit.


**`highpModelNormalViewMatrix : mat3`** — View-space normal matrix of the model computed on CPU using 64-bit.


**Sorgente playground (`modelExample`)**

```js
import 'scenes/shaderball';
import { positionWorld, modelPosition, time, color } from 'three/tsl';

// Calculate the world-space vector from the model's center pivot
const localOffset = positionWorld.sub( modelPosition );

// Get the distance from the center of the model
const distance = localOffset.length();

// Create animated concentric wave ripples expanding from the model's center
const wave = distance.sub( time.mul( .3 ) ).mul( 7.0 );
const ripple = wave.sin().abs().oneMinus().pow( 3.0 ); // Soft, high-contrast glow bands

// Mix a sleek dark metallic blue with glowing neon energy ripples
model.material.colorNode = ripple.mix( color( 0x050c18 ), color( 0xffaa00 ) );
```


## Screen

Screen nodes return values related to the current frame buffer, either normalized or in physical pixel units considering the current device pixel ratio (DPR).

**Playground example:** Screen-Space Projection (`screenExample`)

**`screenUV : vec2`** — Returns the normalized frame buffer coordinate.


**`screenCoordinate : vec2`** — Returns the frame buffer coordinate in physical pixel units.


**`screenSize : vec2`** — Returns the frame buffer size in physical pixel units.


**`screenDPR : float`** — Returns the device pixel ratio (DPR).


**Sorgente playground (`screenExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { screenUV, texture } from 'three/tsl';

// Load a test grid texture and disable flipY on the texture instance
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
map.flipY = false;

// Project the texture directly onto screen-space coordinates
// The texture will appear completely fixed to the 2D screen as you orbit or pan the camera!
model.material.colorNode = texture( map, screenUV );
```


## Viewport

Viewport nodes return values and textures representing the screen-space viewport area. They are relative to the active viewport region and support physical pixel units, enabling advanced screen-space effects like refraction, depth testing, and volumetric rendering.

**Playground example:** Glass Refraction (`refractionExample`)
**Playground example:** Depth Refraction (`depthVolumeExample`)
**Playground example:** Private Glass (`privateGlassExample`)
**Playground example:** Invert Glass (`invertExample`)

**`viewport : vec4`** — Returns the viewport dimension in physical pixel units.


**`viewportUV : vec2`** — Returns the normalized viewport coordinate.


**`viewportCoordinate : vec2`** — Returns the viewport coordinate in physical pixel units.


**`viewportSize : vec2`** — Returns the viewport size in physical pixel units.


### Texture

**`viewportSharedTexture( uv?, level? )`** — Accesses the screen framebuffer texture already rendered in the current scene, sharing a single texture instance across all calls for optimal performance while preserving render order.

- **uv**: `Node` - (Optional) Coordinate node used for sampling the shared viewport texture. Defaults to `screenUV`.
- **level**: `Node` - (Optional) Mipmap level node to sample from. Defaults to `null`.


**`viewportMipTexture( uv?, level?, framebufferTexture? )`** — Returns a viewport texture with mipmap generation enabled for blurred or LOD screen-space effects.

- **uv**: `Node` - (Optional) Coordinate node used for sampling the viewport texture. Defaults to `screenUV`.
- **level**: `Node` - (Optional) Mipmap level node to sample from. Defaults to `null`.
- **framebufferTexture**: `FramebufferTexture` - (Optional) Custom framebuffer texture instance. Defaults to `null`.


### Depth

**`viewportLinearDepth : float`** — Returns the linear (orthographic) depth value of the current fragment.


**`viewportDepthTexture( uv?, level? )`** — Returns the depth texture of the current viewport for screen-space depth evaluation and volume effects.

- **uv**: `Node` - (Optional) Coordinate node used for sampling the depth texture. Defaults to `screenUV`.
- **level**: `Node` - (Optional) Mipmap level node to sample from. Defaults to `null`.


**`projectionDepth( depth, near, far ) : float`** — Returns the depth value as produced by the camera's projection matrix. Converts logarithmic depth when `renderer.logarithmicDepthBuffer` is enabled, otherwise returns `depth` unchanged.

- **depth**: `float` - Depth value, e.g. sampled from a depth texture.
- **near**: `float` - The camera's near value.
- **far**: `float` - The camera's far value.


**`isBackgroundDepth( depth ) : bool`** — Returns `true` if the depth value belongs to the background (the cleared far plane). Takes the renderer's reversed depth buffer into account.

- **depth**: `float` - Depth value, e.g. sampled from a depth texture.


> AI: Prefer `isBackgroundDepth( depth )` over manual checks like `depth.greaterThanEqual( 1.0 )` or `depth.equal( 1.0 )` to detect background pixels in post-processing, since the far plane is `0` with a reversed depth buffer.

### Utils

**`viewportSafeUV( uv? )`** — Generates depth-aware safe UV coordinates for screen-space refraction. Performs depth testing to prevent foreground objects located in front of the refractive surface from leaking into the refraction sample. Returns `vec2`.

- **uv**: `vec2` - (Optional) Refracted UV coordinate node to evaluate. Defaults to `screenUV`.


**Sorgente playground (`refractionExample`)**

```js
import 'scenes/shaderball';
import { color, normalLocal, positionLocal, modelNormalMatrix, viewportUV, viewportSharedTexture, positionView, positionViewDirection } from 'three/tsl';

// 1. Isolate high-frequency surface details by subtracting
// the smooth base normal from the actual geometry normal
const smoothNormal = positionLocal.normalize();
const detailNormal = normalLocal.sub( smoothNormal );

// 2. Transform the detail normal to view-space
const detailNormalView = modelNormalMatrix.mul( detailNormal );

// 3. Calculate a refracted UV coordinate using only the details normal (scaled by camera distance)
const distance = positionView.negate().dot( positionViewDirection );
const refractedUV = viewportUV.add( detailNormalView.xy.mul( 0.4 ).div( distance ) );

// 4. Sample the background scene using the refracted UV
model.material.backdropNode = viewportSharedTexture( refractedUV ).mul( color( 0x7dd3fc ) );
model.material.transparent = true;
```

**Sorgente playground (`depthVolumeExample`)**

```js
import 'scenes/shaderball';
import { color, normalLocal, positionLocal, modelNormalMatrix, viewportUV, viewportSharedTexture, positionView, positionViewDirection, viewportLinearDepth, linearDepth, cameraNear, cameraFar } from 'three/tsl';
import { hashBlur } from 'three/addons/tsl/display/hashBlur.js';

// 1. Isolate high-frequency surface details by subtracting
// the smooth base normal from the actual geometry normal
const smoothNormal = positionLocal.normalize();
const detailNormal = normalLocal.sub( smoothNormal );

// 2. Transform the detail normal to view-space
const detailNormalView = modelNormalMatrix.mul( detailNormal );

// 3. Calculate a refracted UV coordinate using only the details normal (scaled by camera distance)
const distance = positionView.negate().dot( positionViewDirection );
const refractedUV = viewportUV.add( detailNormalView.xy.mul( 0.4 ).div( distance ) );

// 4. Calculate the distance (thickness) between the surface and the background in actual scene units
const thickness = viewportLinearDepth.sub( linearDepth() ).mul( cameraFar.sub( cameraNear ) );

// 5. Compute the blur amount based on depth (objects further behind look blurrier)
const blurAmount = thickness.mul( 0.025 ).clamp( 0.0, 0.12 );

// 6. Sample the background scene with hash-blur at the refracted coordinates
model.material.backdropNode = hashBlur( viewportSharedTexture( refractedUV ), blurAmount ).mul( color( 0x7dd3fc ) );
model.material.transparent = true;
```

**Sorgente playground (`privateGlassExample`)**

```js
import 'scenes/shaderball';
import { viewportSharedTexture, viewportUV, viewportSize, vec2 } from 'three/tsl';

// 1. Correct for screen aspect ratio to keep the mosaic cells perfectly square
const blocksY = 40.0;
const blocksX = viewportSize.x.div( viewportSize.y ).mul( blocksY );
const blocks = vec2( blocksX, blocksY );

// 2. Quantize the screen coordinates into a grid (pixelation effect)
const pixelGrid = viewportSharedTexture( viewportUV.mul( blocks ).floor().div( blocks ) );

// 3. Sample the standard texture at the quantized screen coordinates
model.material.colorNode = pixelGrid;
model.material.transparent = true;
```

**Sorgente playground (`invertExample`)**

```js
import 'scenes/shaderball';
import * as THREE from 'three';
import { viewportSharedTexture } from 'three/tsl';

// Replace the material with a transparent NodeMaterial
model.material = new THREE.NodeMaterial();
model.material.colorNode = viewportSharedTexture().rgb.oneMinus();
model.material.transparent = true;
```
