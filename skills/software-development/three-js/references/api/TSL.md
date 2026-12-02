> Three.js r187 · Altre pagine API · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TSL.html.md) · [API online](https://threejs.org/docs/pages/TSL.html)

<a id="TSL"></a>

# TSL

<a id="Properties"></a>

## Properties

<a id="EPSILON"></a>

### .EPSILON : Node.<float> (constant)

A small value used to handle floating-point precision errors.

<a id="HALF_PI"></a>

### .HALF_PI : Node.<float> (constant)

Represents PI / 2.

<a id="INFINITY"></a>

### .INFINITY : Node.<float> (constant)

Represents infinity.

<a id="PI"></a>

### .PI : Node.<float> (constant)

Represents PI.

<a id="PI2"></a>

### .PI2 : Node.<float> (constant)

Represents PI \* 2. Please use the non-deprecated version `TWO_PI`.

**Deprecated:** Yes

<a id="TBNViewMatrix"></a>

### .TBNViewMatrix : Node.<mat3> (constant)

TSL object that represents the TBN matrix in view space.

<a id="TWO_PI"></a>

### .TWO_PI : Node.<float> (constant)

Represents PI \* 2.

<a id="alphaLine"></a>

### .alphaLine : Node.<float> (constant)

TSL fragment node that computes the shape/coverage (alpha) of the fat line segment. Handles dash/gap generation, alpha-to-coverage rendering, and round endcaps.

<a id="alphaT"></a>

### .alphaT : PropertyNode.<float> (constant)

TSL object that represents the shader variable `AlphaT`.

<a id="ambientOcclusion"></a>

### .ambientOcclusion : PropertyNode.<float> (constant)

TSL object that represents the shader variable `AmbientOcclusion`. If no value is assigned to this property, it defaults to a placeholder value of `1.0`.

<a id="anisotropy"></a>

### .anisotropy : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Anisotropy`.

<a id="anisotropyB"></a>

### .anisotropyB : PropertyNode.<vec3> (constant)

TSL object that represents the shader variable `AnisotropyB`.

<a id="anisotropyT"></a>

### .anisotropyT : PropertyNode.<vec3> (constant)

TSL object that represents the shader variable `AnisotropyT`.

<a id="applyVarianceClipping"></a>

### .applyVarianceClipping (constant)

Variance clipping in YCoCg space (Salvi, GDC 2016). Uses the colour moments gathered by [collectNeighborhood](#collectNeighborhood); `gamma` widens the AABB and is kept out of the gather so the neighbourhood pass stays independent of the per-pixel motion factor.

<a id="attenuationColor"></a>

### .attenuationColor : PropertyNode.<color> (constant)

TSL object that represents the shader variable `AttenuationColor`.

<a id="attenuationDistance"></a>

### .attenuationDistance : PropertyNode.<float> (constant)

TSL object that represents the shader variable `AttenuationDistance`.

<a id="backgroundBlurriness"></a>

### .backgroundBlurriness : Node.<float> (constant)

TSL object that represents the scene's background blurriness.

<a id="backgroundIntensity"></a>

### .backgroundIntensity : Node.<float> (constant)

TSL object that represents the scene's background intensity.

<a id="backgroundRotation"></a>

### .backgroundRotation : Node.<mat4> (constant)

TSL object that represents the scene's background rotation.

<a id="beautyTexelFromScreen"></a>

### .beautyTexelFromScreen (constant)

Maps a resolve (screen) texel to the corresponding beauty-input texel when resolutions differ.

<a id="bitangentGeometry"></a>

### .bitangentGeometry : Node.<vec3> (constant)

TSL object that represents the bitangent attribute of the current rendered object.

<a id="bitangentLocal"></a>

### .bitangentLocal : Node.<vec3> (constant)

TSL object that represents the vertex bitangent in local space of the current rendered object.

<a id="bitangentView"></a>

### .bitangentView : Node.<vec3> (constant)

TSL object that represents the vertex bitangent in view space of the current rendered object.

<a id="bitangentViewFrame"></a>

### .bitangentViewFrame : Node.<vec3> (constant)

Bitangent vector in view space, computed dynamically from geometry and UV derivatives. Complements the tangentViewFrame for constructing the tangent space basis.

Reference: http://www.thetenthplanet.de/archives/1180

<a id="bitangentWorld"></a>

### .bitangentWorld : Node.<vec3> (constant)

TSL object that represents the vertex bitangent in world space of the current rendered object.

<a id="cameraFar"></a>

### .cameraFar : UniformNode.<float> (constant)

TSL object that represents the `far` value of the camera used for the current render.

<a id="cameraIndex"></a>

### .cameraIndex : UniformNode.<uint> (constant)

TSL object that represents the current `index` value of the camera if used ArrayCamera.

<a id="cameraNear"></a>

### .cameraNear : UniformNode.<float> (constant)

TSL object that represents the `near` value of the camera used for the current render.

<a id="cameraNormalMatrix"></a>

### .cameraNormalMatrix : UniformNode.<mat3> (constant)

TSL object that represents the normal matrix of the camera used for the current render.

<a id="cameraPosition"></a>

### .cameraPosition : UniformNode.<vec3> (constant)

TSL object that represents the position in world space of the camera used for the current render.

<a id="cameraProjectionMatrix"></a>

### .cameraProjectionMatrix : UniformNode.<mat4> (constant)

TSL object that represents the projection matrix of the camera used for the current render.

<a id="cameraProjectionMatrixInverse"></a>

### .cameraProjectionMatrixInverse : UniformNode.<mat4> (constant)

TSL object that represents the inverse projection matrix of the camera used for the current render.

<a id="cameraViewMatrix"></a>

### .cameraViewMatrix : UniformNode.<mat4> (constant)

TSL object that represents the view matrix of the camera used for the current render.

<a id="cameraViewport"></a>

### .cameraViewport : UniformNode.<vec4> (constant)

TSL object that represents the viewport of the camera used for the current render.

<a id="cameraWorldMatrix"></a>

### .cameraWorldMatrix : UniformNode.<mat4> (constant)

TSL object that represents the world matrix of the camera used for the current render.

<a id="clearcoat"></a>

### .clearcoat : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Clearcoat`.

<a id="clearcoatNormalView"></a>

### .clearcoatNormalView : Node.<vec3> (constant)

TSL object that represents the clearcoat vertex normal of the current rendered object in view space.

<a id="clearcoatRoughness"></a>

### .clearcoatRoughness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `ClearcoatRoughness`.

<a id="clipSpace"></a>

### .clipSpace : VaryingNode.<vec4> (constant)

TSL object that represents the clip space position of the current rendered object.

<a id="clipToAABB"></a>

### .clipToAABB (constant)

Clips the history sample to the neighbourhood AABB by projecting it toward the box centre. Reference: https://github.com/playdeadgames/temporal

<a id="collectNeighborhood"></a>

### .collectNeighborhood (constant)

Single 3×3 neighbourhood pass over the beauty buffer. One textureLoad per tap feeds both the YCoCg variance-clipping box (colour) and the SSR ray-length statistics (alpha), which previously required two separate 3×3 fetches of the same texture.

Sampling is done on the beauty-texel grid (`beautyTexel + offset`), so the taps are distinct source texels even when the beauty buffer is lower resolution than the resolve pass (upscaling).

<a id="computeFrustumSize"></a>

### .computeFrustumSize (constant)

World-space frustum height at `viewZ`. Algorithm originally from REBLUR (NRD). `tanHalfFovY` is `tan( verticalFov / 2 )`, hoisted by the caller since it is loop-invariant.

<a id="computeHitDistFactor"></a>

### .computeHitDistFactor (constant)

Maps world-space SSR ray length to `[0, 1]`. Environment rays (`worldRayLength == 0`) map to `1`. Algorithm originally from REBLUR (NRD).

<a id="dashSize"></a>

### .dashSize : PropertyNode.<float> (constant)

TSL object that represents the shader variable `dashSize`.

<a id="deltaTime"></a>

### .deltaTime : UniformNode.<float> (constant)

Represents the delta time in seconds.

<a id="depth"></a>

### .depth : ViewportDepthNode (constant)

TSL object that represents the depth value for the current fragment.

<a id="diffuseColor"></a>

### .diffuseColor : PropertyNode.<vec4> (constant)

TSL object that represents the shader variable `DiffuseColor`.

<a id="diffuseColorDistance"></a>

### .diffuseColorDistance (constant)

Chromatic color-similarity distance between two linear base colors (albedo).

<a id="diffuseContribution"></a>

### .diffuseContribution : PropertyNode.<vec3> (constant)

TSL object that represents the shader variable `DiffuseContribution`.

<a id="diffuseRoughness"></a>

### .diffuseRoughness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `DiffuseRoughness`.

<a id="dispersion"></a>

### .dispersion : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Dispersion`.

<a id="drawIndex"></a>

### .drawIndex : IndexNode (constant)

TSL object that represents the index of a draw call.

<a id="emissive"></a>

### .emissive : PropertyNode.<vec3> (constant)

TSL object that represents the shader variable `EmissiveColor`.

<a id="faceDirection"></a>

### .faceDirection : Node.<float> (constant)

TSL object that represents the front facing status as a number instead of a bool. `1` means front facing, `-1` means back facing.

<a id="frameGroup"></a>

### .frameGroup : UniformGroupNode (constant)

TSL object that represents a shared uniform group node which is updated once per frame.

<a id="frameId"></a>

### .frameId : UniformNode.<uint> (constant)

Represents the current frame ID.

<a id="frontFacing"></a>

### .frontFacing : FrontFacingNode.<bool> (constant)

TSL object that represents whether a primitive is front or back facing

<a id="gapSize"></a>

### .gapSize : PropertyNode.<float> (constant)

TSL object that represents the shader variable `gapSize`.

<a id="getSpecularDominantDirection"></a>

### .getSpecularDominantDirection (constant)

Specular dominant direction — smooth surfaces lean toward reflection, rough toward normal.

<a id="getTemporalVarianceFactor"></a>

### .getTemporalVarianceFactor (constant)

Temporal accumulation variance factor in `[0, 1]`. Higher values mean more history confidence.

<a id="ggxReflectionSample"></a>

### .ggxReflectionSample (constant)

Importance-samples the GGX/VNDF specular lobe for one pixel and returns the reflected ray direction plus the Monte-Carlo weight to apply to the gathered radiance, along with the GGX terms the SSR env-miss MIS fallback needs.

<a id="globalId"></a>

### .globalId : ComputeBuiltinNode.<uvec3> (constant)

A non-linearized 3-dimensional representation of the current invocation's position within a 3D global grid.

<a id="highpModelNormalViewMatrix"></a>

### .highpModelNormalViewMatrix : Node.<mat3> (constant)

TSL object that represents the object's model normal view in `highp` precision which is achieved by computing the matrix in JS and not in the shader.

<a id="highpModelViewMatrix"></a>

### .highpModelViewMatrix : Node.<mat4> (constant)

TSL object that represents the object's model view in `highp` precision which is achieved by computing the matrix in JS and not in the shader.

<a id="instanceIndex"></a>

### .instanceIndex : IndexNode (constant)

TSL object that contextually represents specific index data depending on the shader stage.

Within the vertex and fragment stages, `instanceIndex` will represent the index of the current mesh instance being evaluated by the shader. In these stages, use `instanceIndex` to modify a mesh based on its instance or to select per-instance data.

```js
// instanceIndex will equal the current mesh's instance index between 0-500
const material = new THREE.BasicNodeMaterial();
material.positionNode = vec3( instanceIndex.mod( 10 ), instanceIndex.div( 10 ), 0 );
const mesh = new THREE.InstancedMesh( geometry, material, 500 );
```

Within the compute stage, `instanceIndex` will represent the global index of a compute invocation within the 3-dimensional compute workgroup load. In this stage, use `instanceIndex` to modify or select data at a given index within a buffer, or derive values from the index itself.

```js
// instanceIndex will equal value between 0 - 255
const computeFn = Fn() => {
	storageBuffer.element( instanceIndex ).assign( instanceIndex );
} )().compute( 255 )
```

<a id="invocationLocalIndex"></a>

### .invocationLocalIndex : IndexNode (constant)

TSL object that represents the index of a compute invocation within the scope of a workgroup.

```js
// Execute 12 compute threads with a workgroup size of 4.
const computeFn = Fn( () => {
	storageBufferOne.element( instanceIndex ).assign( invocationLocalIndex );
	storageBufferTwo.element( instanceIndex ).assign( workgroupId.x );
} )().compute( 12, [ 4 ] );
// instanceIndex =  [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 ];
// Buffer One ( Invocation Local Index ) =     [ 0, 1, 2, 3, 0, 1, 2, 3, 0, 1, 2, 3 ];
// Buffer Two ( Workgroup ID )           =     [ 0, 0, 0, 0, 1, 1, 1, 1, 2, 2, 2, 2 ];
```

<a id="invocationSubgroupIndex"></a>

### .invocationSubgroupIndex : IndexNode (constant)

TSL object that represents the index of a compute invocation within the scope of a subgroup.

```js
// Execute 12 compute threads with a workgroup size of 12. Example assumes a subgroup size of 3.
const computeFn = Fn( () => {
	storageBufferOne.element( instanceIndex ).assign( invocationSubgroupIndex );
	storageBufferTwo.element( instanceIndex ).assign( subgroupIndex );
} )().compute( 12, [ 12 ] );
// instanceIndex =  [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 ];
// Buffer One ( Invocation Subgroup Index ) =  [ 0, 1, 2, 0, 1, 2, 0, 1, 2, 0, 1, 2 ];
// Buffer Two ( Subgroup Index )            =  [ 0, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3 ];
```

<a id="ior"></a>

### .ior : PropertyNode.<float> (constant)

TSL object that represents the shader variable `IOR`.

<a id="iridescence"></a>

### .iridescence : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Iridescence`.

<a id="iridescenceIOR"></a>

### .iridescenceIOR : PropertyNode.<float> (constant)

TSL object that represents the shader variable `IridescenceIOR`.

<a id="iridescenceThickness"></a>

### .iridescenceThickness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `IridescenceThickness`.

<a id="karisTemporalBlend"></a>

### .karisTemporalBlend (constant)

Inverse-luminance temporal blend with optional adaptive trust (Karis-style).

<a id="lobeNormalFalloff"></a>

### .lobeNormalFalloff (constant)

Loop-invariant part of the adaptive normal edge-stopping weight: the Gaussian falloff constant `2·EXP_WEIGHT_SCALE / lobeHalfAngle²`. `roughness`/`aggressivity`/`invNormalPhi` are constant across the kernel, so this is hoisted out of the tap loop and evaluated once per pixel. Lobe half-angle from REBLUR (NRD).

<a id="lobeNormalWeight"></a>

### .lobeNormalWeight (constant)

Adaptive lobe normal edge-stopping weight

Evaluated entirely in cosine space: with `angle² ≈ 2(1 − cosθ)`, the original `exp( −SCALE·angle/halfAngle )` becomes a Gaussian `exp( falloff·(cosθ − 1) )`, so a single `exp` replaces the per-tap `acos`. Matches the original at the half-angle for narrow lobes and is slightly more permissive for wide (diffuse) ones.

<a id="localId"></a>

### .localId : ComputeBuiltinNode.<uvec3> (constant)

A non-linearized 3-dimensional representation of the current invocation's position within a 3D workgroup grid.

<a id="mapAo"></a>

### .mapAo (constant)

Maps an AO factor for edge-stopping comparisons.

<a id="materialAO"></a>

### .materialAO : Node.<float> (constant)

TSL object that represents the ambient occlusion map of the current material. The value is composed via `aoMap.r` - 1 \* `aoMapIntensity` + 1.

<a id="materialAlphaTest"></a>

### .materialAlphaTest : Node.<float> (constant)

TSL object that represents alpha test of the current material.

<a id="materialAnisotropy"></a>

### .materialAnisotropy : Node.<vec2> (constant)

TSL object that represents the anisotropy of the current material.

<a id="materialAnisotropyVector"></a>

### .materialAnisotropyVector : Node.<vec2> (constant)

TSL object that represents the anisotropy vector of the current material.

<a id="materialAttenuationColor"></a>

### .materialAttenuationColor : Node.<vec3> (constant)

TSL object that represents the attenuation color of the current material.

<a id="materialAttenuationDistance"></a>

### .materialAttenuationDistance : Node.<float> (constant)

TSL object that represents the attenuation distance of the current material.

<a id="materialClearcoat"></a>

### .materialClearcoat : Node.<float> (constant)

TSL object that represents the clearcoat of the current material. The value is composed via `clearcoat` \* `clearcoatMap.r`

<a id="materialClearcoatNormal"></a>

### .materialClearcoatNormal : Node.<vec3> (constant)

TSL object that represents the clearcoat normal of the current material. The value will be either `clearcoatNormalMap` or `normalView`.

<a id="materialClearcoatRoughness"></a>

### .materialClearcoatRoughness : Node.<float> (constant)

TSL object that represents the clearcoat roughness of the current material. The value is composed via `clearcoatRoughness` \* `clearcoatRoughnessMap.r`.

<a id="materialColor"></a>

### .materialColor : Node.<vec3> (constant)

TSL object that represents the diffuse color of the current material. The value is composed via `color` \* `map`.

<a id="materialDiffuseRoughness"></a>

### .materialDiffuseRoughness : Node.<float> (constant)

TSL object that represents the diffuse roughness of the current material. The value is composed via `diffuseRoughness` \* `diffuseRoughnessMap.r`.

<a id="materialDispersion"></a>

### .materialDispersion : Node.<float> (constant)

TSL object that represents the dispersion of the current material.

<a id="materialEmissive"></a>

### .materialEmissive : Node.<vec3> (constant)

TSL object that represents the emissive color of the current material. The value is composed via `emissive` \* `emissiveIntensity` \* `emissiveMap`.

<a id="materialEnvIntensity"></a>

### .materialEnvIntensity : Node.<float> (constant)

TSL object that represents the intensity of environment maps of PBR materials. When `material.envMap` is set, the value is `material.envMapIntensity` otherwise `scene.environmentIntensity`.

<a id="materialEnvRotation"></a>

### .materialEnvRotation : Node.<mat4> (constant)

TSL object that represents the rotation of environment maps. When `material.envMap` is set, the value is `material.envMapRotation`. `scene.environmentRotation` controls the rotation of `scene.environment` or `scene.environmentNode` instead.

<a id="materialIOR"></a>

### .materialIOR : Node.<float> (constant)

TSL object that represents the IOR of the current material.

<a id="materialIridescence"></a>

### .materialIridescence : Node.<float> (constant)

TSL object that represents the iridescence of the current material.

<a id="materialIridescenceIOR"></a>

### .materialIridescenceIOR : Node.<float> (constant)

TSL object that represents the iridescence IOR of the current material.

<a id="materialIridescenceThickness"></a>

### .materialIridescenceThickness : Node.<float> (constant)

TSL object that represents the iridescence thickness of the current material.

<a id="materialLightMap"></a>

### .materialLightMap : Node.<vec3> (constant)

TSL object that represents the light map of the current material. The value is composed via `lightMapIntensity` \* `lightMap.rgb`.

<a id="materialLineDashOffset"></a>

### .materialLineDashOffset : Node.<float> (constant)

TSL object that represents the dash offset of the current line material.

<a id="materialLineDashSize"></a>

### .materialLineDashSize : Node.<float> (constant)

TSL object that represents the dash size of the current dashed line material.

<a id="materialLineGapSize"></a>

### .materialLineGapSize : Node.<float> (constant)

TSL object that represents the gap size of the current dashed line material.

<a id="materialLineScale"></a>

### .materialLineScale : Node.<float> (constant)

TSL object that represents the scale of the current dashed line material.

<a id="materialLineWidth"></a>

### .materialLineWidth : Node.<float> (constant)

TSL object that represents the line width of the current line material.

<a id="materialMetalness"></a>

### .materialMetalness : Node.<float> (constant)

TSL object that represents the metalness of the current material. The value is composed via `metalness` \* `metalnessMap.b`.

<a id="materialNormal"></a>

### .materialNormal : Node.<vec3> (constant)

TSL object that represents the normal of the current material. The value will be either `normalMap` \* `normalScale`, `bumpMap` \* `bumpScale` or `normalView`.

<a id="materialOpacity"></a>

### .materialOpacity : Node.<float> (constant)

TSL object that represents the opacity of the current material. The value is composed via `opacity` \* `alphaMap`.

<a id="materialPointSize"></a>

### .materialPointSize : Node.<float> (constant)

TSL object that represents the point size of the current points material.

<a id="materialReflectivity"></a>

### .materialReflectivity : Node.<float> (constant)

TSL object that represents the reflectivity of the current material.

<a id="materialRefractionRatio"></a>

### .materialRefractionRatio : UniformNode.<float> (constant)

TSL object that represents the refraction ratio of the material used for rendering the current object.

<a id="materialRetroreflectivity"></a>

### .materialRetroreflectivity : Node.<float> (constant)

TSL object that represents the retroreflective strength of the current material.

<a id="materialRotation"></a>

### .materialRotation : Node.<float> (constant)

TSL object that represents the rotation of the current sprite material.

<a id="materialRoughness"></a>

### .materialRoughness : Node.<float> (constant)

TSL object that represents the roughness of the current material. The value is composed via `roughness` \* `roughnessMap.g`.

<a id="materialSheen"></a>

### .materialSheen : Node.<vec3> (constant)

TSL object that represents the sheen color of the current material. The value is composed via `sheen` \* `sheenColor` \* `sheenColorMap`.

<a id="materialSheenRoughness"></a>

### .materialSheenRoughness : Node.<float> (constant)

TSL object that represents the sheen roughness of the current material. The value is composed via `sheenRoughness` \* `sheenRoughnessMap.a`.

<a id="materialShininess"></a>

### .materialShininess : Node.<float> (constant)

TSL object that represents the shininess of the current material.

<a id="materialSpecular"></a>

### .materialSpecular : Node.<vec3> (constant)

TSL object that represents the specular of the current material.

<a id="materialSpecularColor"></a>

### .materialSpecularColor : Node.<vec3> (constant)

TSL object that represents the specular color of the current material. The value is composed via `specularColor` \* `specularMap.rgb`.

<a id="materialSpecularIntensity"></a>

### .materialSpecularIntensity : Node.<float> (constant)

TSL object that represents the specular intensity of the current material. The value is composed via `specularIntensity` \* `specularMap.a`.

<a id="materialSpecularStrength"></a>

### .materialSpecularStrength : Node.<float> (constant)

TSL object that represents the specular strength of the current material. The value is composed via `specularMap.r`.

<a id="materialThickness"></a>

### .materialThickness : Node.<float> (constant)

TSL object that represents the thickness of the current material. The value is composed via `thickness` \* `thicknessMap.g`.

<a id="materialTransmission"></a>

### .materialTransmission : Node.<float> (constant)

TSL object that represents the transmission of the current material. The value is composed via `transmission` \* `transmissionMap.r`.

<a id="mediumpModelViewMatrix"></a>

### .mediumpModelViewMatrix : Node.<mat4> (constant)

TSL object that represents the object's model view in `mediump` precision.

<a id="metalness"></a>

### .metalness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Metalness`.

<a id="misPowerHeuristic"></a>

### .misPowerHeuristic (constant)

MIS power heuristic with β = 2: `pdfA² / (pdfA² + pdfB²)`. Weights the contribution of the strategy that produced `pdfA` against the other strategy.

See:

*   Eric Veach, \*Optimally Combining Sampling Techniques for Monte Carlo Rendering\*

<a id="modelDirection"></a>

### .modelDirection : ModelNode.<vec3> (constant)

TSL object that represents the object's direction in world space.

<a id="modelNormalMatrix"></a>

### .modelNormalMatrix : UniformNode.<mat3> (constant)

TSL object that represents the object's normal matrix.

<a id="modelPosition"></a>

### .modelPosition : ModelNode.<vec3> (constant)

TSL object that represents the object's position in world space.

<a id="modelRadius"></a>

### .modelRadius : ModelNode.<float> (constant)

TSL object that represents the object's radius.

<a id="modelScale"></a>

### .modelScale : ModelNode.<vec3> (constant)

TSL object that represents the object's scale in world space.

<a id="modelViewMatrix"></a>

### .modelViewMatrix : Node.<mat4> (constant)

TSL object that represents the object's model view matrix.

<a id="modelViewPosition"></a>

### .modelViewPosition : ModelNode.<vec3> (constant)

TSL object that represents the object's position in view/camera space.

<a id="modelViewProjection"></a>

### .modelViewProjection : VaryingNode.<vec4> (constant)

TSL object that represents the position in clip space after the model-view-projection transform of the current rendered object.

<a id="modelWorldMatrix"></a>

### .modelWorldMatrix : ModelNode.<mat4> (constant)

TSL object that represents the object's world matrix.

<a id="modelWorldMatrixInverse"></a>

### .modelWorldMatrixInverse : UniformNode.<mat4> (constant)

TSL object that represents the object's inverse world matrix.

<a id="mvpLine"></a>

### .mvpLine : Node.<vec4> (constant)

TSL node acting as a custom Model-View-Projection (MVP) for fat lines, expanding 3D segments into screen/world-facing ribbons of a specified width.

<a id="normalFlat"></a>

### .normalFlat : Node.<vec3> (constant)

TSL object that represents the flat vertex normal of the current rendered object in view space.

<a id="normalGeometry"></a>

### .normalGeometry : Node.<vec3> (constant)

TSL object that represents the normal attribute of the current rendered object in local space.

<a id="normalLocal"></a>

### .normalLocal : Node.<vec3> (constant)

TSL object that represents the vertex normal of the current rendered object in local space.

<a id="normalView"></a>

### .normalView : Node.<vec3> (constant)

TSL object that represents the vertex normal of the current rendered object in view space.

<a id="normalViewGeometry"></a>

### .normalViewGeometry : Node.<vec3> (constant)

TSL object that represents the vertex normal of the current rendered object in view space.

<a id="normalWorld"></a>

### .normalWorld : Node.<vec3> (constant)

TSL object that represents the vertex normal of the current rendered object in world space.

<a id="normalWorldGeometry"></a>

### .normalWorldGeometry : Node.<vec3> (constant)

TSL object that represents the vertex normal of the current rendered object in world space.

<a id="numWorkgroups"></a>

### .numWorkgroups : ComputeBuiltinNode.<uvec3> (constant)

Represents the number of workgroups dispatched by the compute shader.

```js
// Run 512 invocations/threads with a workgroup size of 128.
const computeFn = Fn(() => {
    // numWorkgroups.x = 4
    storageBuffer.element(0).assign(numWorkgroups.x)
})().compute(512, [128]);
// Run 512 invocations/threads with the default workgroup size of 64.
const computeFn = Fn(() => {
    // numWorkgroups.x = 8
    storageBuffer.element(0).assign(numWorkgroups.x)
})().compute(512);
```

<a id="objectGroup"></a>

### .objectGroup : UniformGroupNode (constant)

TSL object that represents a uniform group node which is updated once per object.

<a id="output"></a>

### .output : PropertyNode.<vec4> (constant)

TSL object that represents the shader variable `Output`.

<a id="parallaxDirection"></a>

### .parallaxDirection : Node.<mat3> (constant)

TSL object that represents the parallax direction.

<a id="planeDistance"></a>

### .planeDistance (constant)

View-space plane distance between two surface points (edge-stopping geometry term).

<a id="pointUV"></a>

### .pointUV : PointUVNode (constant)

TSL object that represents the uv coordinates of points.

<a id="pointWidth"></a>

### .pointWidth : PropertyNode.<float> (constant)

TSL object that represents the shader variable `pointWidth`.

<a id="positionGeometry"></a>

### .positionGeometry : AttributeNode.<vec3> (constant)

TSL object that represents the position attribute of the current rendered object.

<a id="positionLocal"></a>

### .positionLocal : AttributeNode.<vec3> (constant)

TSL object that represents the transformed vertex position in local space of the current rendered object.

The term "transformed" indicates that an object or material's properties, such as skinning, batch, instancing, or displacement mapping, will change the vertex position of the node when present. To use the pre-transformed local space position of the object, use [positionGeometry](#positionGeometry).

<a id="positionPrevious"></a>

### .positionPrevious : AttributeNode.<vec3> (constant)

TSL object that represents the previous vertex position in local space of the current rendered object. Used in context of [VelocityNode](VelocityNode.md) for rendering motion vectors.

<a id="positionView"></a>

### .positionView : VaryingNode.<vec3> (constant)

TSL object that represents the vertex position in view space of the current rendered object.

<a id="positionViewDirection"></a>

### .positionViewDirection : VaryingNode.<vec3> (constant)

TSL object that represents the position view direction of the current rendered object.

<a id="positionWorld"></a>

### .positionWorld : VaryingNode.<vec3> (constant)

TSL object that represents the vertex position in world space of the current rendered object.

<a id="positionWorldDirection"></a>

### .positionWorldDirection : Node.<vec3> (constant)

TSL object that represents the position world direction of the current rendered object.

<a id="projectWorldToUV"></a>

### .projectWorldToUV (constant)

Projects a world-space position into previous-frame UV coordinates.

<a id="recurrentDenoise"></a>

### .recurrentDenoise (constant)

<a id="reflectVector"></a>

### .reflectVector : Node.<vec3> (constant)

Used for sampling cube maps when using cube reflection mapping.

<a id="reflectView"></a>

### .reflectView : Node.<vec3> (constant)

The reflect vector in view space.

<a id="refractVector"></a>

### .refractVector : Node.<vec3> (constant)

Used for sampling cube maps when using cube refraction mapping.

<a id="refractView"></a>

### .refractView : Node.<vec3> (constant)

The refract vector in view space.

<a id="renderGroup"></a>

### .renderGroup : UniformGroupNode (constant)

TSL object that represents a shared uniform group node which is updated once per render.

<a id="reprojectHitPoint"></a>

### .reprojectHitPoint (constant)

Parallax-corrected hit-point reprojection into previous-frame UVs.

<a id="reprojectionStretchConfidence"></a>

### .reprojectionStretchConfidence (constant)

Reprojection-stretch confidence — detects history magnification (surface stretching).

Differentiates the per-pixel history UV with hardware screen-space derivatives to form the reprojection Jacobian `J = ∂(historyPixel)/∂(screenPixel)`, then returns its **minimum singular value**, clamped to `[0,1]`.

`σ_min < 1` means the most-stretched axis magnifies history — a few history pixels are smeared over many current pixels (e.g. a surface seen at grazing in the previous frame, face-on now), so history is undersampled and its confidence should be reduced. `σ_min ≥ 1` (history minified) is safe and clamps to 1. Using the minimum singular value rather than the Jacobian determinant catches anisotropic 1-D stretch that an area-only measure would smear out.

Works for any reprojection (surface-velocity or parallax hit-point) since it differentiates the final history UV, so the same factor applies to both the diffuse and specular paths.

<a id="retroreflectivity"></a>

### .retroreflectivity : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Retroreflectivity`.

<a id="roughness"></a>

### .roughness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Roughness`.

<a id="sampleBilinearTap"></a>

### .sampleBilinearTap (constant)

Single bilinear history tap with plane-distance and normal confidence.

<a id="sampleHistory4Tap"></a>

### .sampleHistory4Tap (constant)

Geometrically-weighted 4-tap bilinear history sample.

<a id="screenCoordinate"></a>

### .screenCoordinate : ScreenNode.<vec2> (constant)

TSL object that represents the current `x`/`y` pixel position on the screen in physical pixel units.

<a id="screenDPR"></a>

### .screenDPR : UniformNode.<float> (constant)

TSL object that represents the current DPR.

<a id="screenSize"></a>

### .screenSize : ScreenNode.<vec2> (constant)

TSL object that represents the screen resolution in physical pixel units.

<a id="screenUV"></a>

### .screenUV : ScreenNode.<vec2> (constant)

TSL object that represents normalized screen coordinates, unitless in `[0, 1]`.

<a id="shadowPositionWorld"></a>

### .shadowPositionWorld : Node.<vec3> (constant)

TSL object that represents the vertex position in world space during the shadow pass.

<a id="sheen"></a>

### .sheen : PropertyNode.<vec3> (constant)

TSL object that represents the shader variable `Sheen`.

<a id="sheenRoughness"></a>

### .sheenRoughness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `SheenRoughness`.

<a id="shininess"></a>

### .shininess : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Shininess`.

<a id="specularColor"></a>

### .specularColor : PropertyNode.<color> (constant)

TSL object that represents the shader variable `SpecularColor`.

<a id="specularColorBlended"></a>

### .specularColorBlended : PropertyNode.<color> (constant)

TSL object that represents the shader variable `SpecularColorBlended`.

<a id="specularF90"></a>

### .specularF90 : PropertyNode.<float> (constant)

TSL object that represents the shader variable `SpecularF90`.

<a id="specularLobeTanHalfAngle"></a>

### .specularLobeTanHalfAngle (constant)

GGX inverse-CDF: half-angle tangent enclosing `percent` of the specular lobe volume. `roughness` is perceptual (alpha = roughness²).

<a id="subgroupIndex"></a>

### .subgroupIndex : IndexNode (constant)

TSL object that represents the index of the subgroup the current compute invocation belongs to. Subgroup indices are local to the workgroups to which they belong.

```js
// Execute 12 compute threads with a workgroup size of 9. Example assumes a subgroup size of 3.
const computeFn = Fn( () => {
	storageBufferOne.element( instanceIndex ).assign( subgroupIndex );
	storageBufferTwo.element( instanceIndex ).assign( workgroupId.x );
} )().compute( 12, [ 9 ] );
// instanceIndex =  [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 ];
// Buffer One ( Subgroup Index ) =  [ 0, 0, 0, 1, 1, 1, 2, 2, 2, 0, 0, 0 ];
// Buffer Two ( Workgroup ID )   =  [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1 ];
```

<a id="subgroupSize"></a>

### .subgroupSize : ComputeBuiltinNode.<uint> (constant)

A device dependent variable that exposes the size of the current invocation's subgroup.

<a id="tangentGeometry"></a>

### .tangentGeometry : Node.<vec4> (constant)

TSL object that represents the tangent attribute of the current rendered object.

<a id="tangentLocal"></a>

### .tangentLocal : Node.<vec3> (constant)

TSL object that represents the vertex tangent in local space of the current rendered object.

<a id="tangentView"></a>

### .tangentView : Node.<vec3> (constant)

TSL object that represents the vertex tangent in view space of the current rendered object.

<a id="tangentViewFrame"></a>

### .tangentViewFrame : Node.<vec3> (constant)

Tangent vector in view space, computed dynamically from geometry and UV derivatives. Useful for normal mapping without precomputed tangents.

Reference: http://www.thetenthplanet.de/archives/1180

<a id="tangentWorld"></a>

### .tangentWorld : Node.<vec3> (constant)

TSL object that represents the vertex tangent in world space of the current rendered object.

<a id="thickness"></a>

### .thickness : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Thickness`.

<a id="time"></a>

### .time : UniformNode.<float> (constant)

Represents the elapsed time in seconds.

<a id="toneMappingExposure"></a>

### .toneMappingExposure : RendererReferenceNode.<vec3> (constant)

TSL object that represents the global tone mapping exposure of the renderer.

<a id="transmission"></a>

### .transmission : PropertyNode.<float> (constant)

TSL object that represents the shader variable `Transmission`.

<a id="velocity"></a>

### .velocity : VelocityNode (constant)

TSL object that represents the velocity of a render pass.

<a id="velocityToUVOffset"></a>

### .velocityToUVOffset (constant)

Converts screen-space velocity (NDC derivative) to a UV reprojection offset.

<a id="vertexIndex"></a>

### .vertexIndex : IndexNode (constant)

TSL object that represents the index of a vertex within a mesh.

<a id="viewport"></a>

### .viewport : ScreenNode.<vec4> (constant)

TSL object that represents the viewport rectangle as `x`, `y`, `width` and `height` in physical pixel units.

<a id="viewportCoordinate"></a>

### .viewportCoordinate : ScreenNode.<vec2> (constant)

TSL object that represents the current `x`/`y` pixel position on the viewport in physical pixel units.

<a id="viewportLinearDepth"></a>

### .viewportLinearDepth : ViewportDepthNode (constant)

TSL object that represents the linear (orthographic) depth value of the current fragment

<a id="viewportSize"></a>

### .viewportSize : ScreenNode.<vec2> (constant)

TSL object that represents the viewport resolution in physical pixel units.

<a id="viewportUV"></a>

### .viewportUV : ScreenNode.<vec2> (constant)

TSL object that represents normalized viewport coordinates, unitless in `[0, 1]`.

<a id="vogelDisk"></a>

### .vogelDisk (constant)

Golden-angle Vogel disk offset.

<a id="workgroupId"></a>

### .workgroupId : ComputeBuiltinNode.<uvec3> (constant)

Represents the 3-dimensional index of the workgroup the current compute invocation belongs to.

```js
// Execute 12 compute threads with a workgroup size of 3.
const computeFn = Fn( () => {
	If( workgroupId.x.mod( 2 ).equal( 0 ), () => {
		storageBuffer.element( instanceIndex ).assign( instanceIndex );
	} ).Else( () => {
		storageBuffer.element( instanceIndex ).assign( 0 );
	} );
} )().compute( 12, [ 3 ] );
// workgroupId.x =  [0, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3];
// Buffer Output =  [0, 1, 2, 0, 0, 0, 6, 7, 8, 0, 0, 0];
```

<a id="workingLuminanceCoefficients"></a>

### .workingLuminanceCoefficients : VarNode.<vec3> (constant)

TSL object that represents the luminance coefficients of the current working color space. It is evaluated once per build, so it can also be used as the default value of a parameter of a function with layout.

<a id="Methods"></a>

## Methods

<a id="Break"></a>

### .Break() : ExpressionNode

TSL function for inserting a `break` expression into the shader.

<a id="Const"></a>

### .Const( node : Node, name : string ) : VarNode

TSL function for creating a const node.

**node**

The node for which a constant should be created.

**name**

The name of the constant in the shader.

<a id="Continue"></a>

### .Continue() : ExpressionNode

TSL function for inserting a `continue` expression into the shader.

<a id="Discard"></a>

### .Discard( conditional : ConditionalNode ) : Node

Represents a `discard` shader operation in TSL.

**conditional**

An optional conditional node. It allows to decide whether the discard should be executed or not.

**Returns:** The `discard` expression.

<a id="If"></a>

### .If( …params : any ) : StackNode

Represent a conditional node using if/else statements.

```js
If( condition, function )
	.ElseIf( condition, function )
	.Else( function )
```

**params**

The parameters for the conditional node.

**Returns:** The conditional node.

<a id="Loop"></a>

### .Loop( …params : LoopNode~Params | loopBodyCallback ) : LoopNode

TSL function for creating a loop node.

**params**

Any number of loop parameters followed by the loop body.

<a id="Return"></a>

### .Return() : ExpressionNode

Represents a `return` shader operation in TSL.

**Returns:** The `return` expression.

<a id="Switch"></a>

### .Switch( …params : any ) : StackNode

Represent a conditional node using switch/case statements.

```js
Switch( value )
	.Case( 1, function )
	.Case( 2, 3, 4, function )
	.Default( function )
```

**params**

The parameters for the conditional node.

**Returns:** The conditional node.

<a id="Var"></a>

### .Var( node : Node, name : string ) : VarNode

TSL function for creating a var node.

**node**

The node for which a variable should be created.

**name**

The name of the variable in the shader.

<a id="abs"></a>

### .abs( x : Node | number ) : Node

Returns the absolute value of the parameter.

**x**

The parameter.

<a id="acesFilmicToneMapping"></a>

### .acesFilmicToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

ACESFilmic tone mapping.

Reference: [https://github.com/selfshadow/ltc\_code/blob/master/webgl/shaders/ltc/ltc\_blit.fs](https://github.com/selfshadow/ltc_code/blob/master/webgl/shaders/ltc/ltc_blit.fs)

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="acos"></a>

### .acos( x : Node | number ) : Node

Returns the arccosine of the parameter.

**x**

The parameter.

<a id="acosh"></a>

### .acosh( x : Node | number ) : Node

Returns the inverse hyperbolic cosine of the parameter.

**x**

The parameter.

<a id="add"></a>

### .add( a : Node, b : Node, …params : Node ) : OperatorNode

Returns the addition of two or more value.

**a**

The first input.

**b**

The second input.

**params**

Additional input parameters.

<a id="afterImage"></a>

### .afterImage( node : Node.<vec4>, damp : Node.<float> | number ) : AfterImageNode

TSL function for creating an after image node for post processing.

**node**

The node that represents the input of the effect.

**damp**

The damping intensity. A higher value means a stronger after image effect.

Default is `0.96`.

<a id="agxToneMapping"></a>

### .agxToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

AgX tone mapping.

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="all"></a>

### .all( x : Node | number ) : Node.<bool>

Returns `true` if all components of `x` are `true`.

**x**

The parameter.

<a id="anaglyphPass"></a>

### .anaglyphPass( scene : Scene, camera : Camera ) : AnaglyphPassNode

TSL function for creating an anaglyph pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="and"></a>

### .and( …nodes : Node ) : OperatorNode

Performs a logical AND operation on multiple nodes.

**nodes**

The input nodes to be combined using AND.

<a id="any"></a>

### .any( x : Node | number ) : Node.<bool>

Returns `true` if any components of `x` are `true`.

**x**

The parameter.

<a id="ao"></a>

### .ao( depthNode : Node.<float>, normalNode : Node.<vec3>, camera : Camera ) : GTAONode

TSL function for creating a Ground Truth Ambient Occlusion (GTAO) effect.

**depthNode**

A node that represents the scene's depth.

**normalNode**

A node that represents the scene's normals.

**camera**

The camera the scene is rendered with.

<a id="array"></a>

### .array( nodeTypeOrValues : string | Array.<Node>, count : number ) : ArrayNode

TSL function for creating an array node.

**nodeTypeOrValues**

A string representing the element type (e.g., 'vec3') or an array containing the default values (e.g., \[ vec3() \]).

**count**

Size of the array.

<a id="asin"></a>

### .asin( x : Node | number ) : Node

Returns the arcsine of the parameter.

**x**

The parameter.

<a id="asinh"></a>

### .asinh( x : Node | number ) : Node

Returns the inverse hyperbolic sine of the parameter.

**x**

The parameter.

<a id="assign"></a>

### .assign( targetNode : Node, sourceNode : Node ) : AssignNode

TSL function for creating an assign node.

**targetNode**

The target node.

**sourceNode**

The source type.

<a id="atan"></a>

### .atan( y : Node | number, x : Node | number ) : Node

Returns the arc-tangent of the parameter. If two parameters are provided, the result is `atan2(y/x)`.

**y**

The y parameter.

**x**

The x parameter.

<a id="atanh"></a>

### .atanh( x : Node | number ) : Node

Returns the inverse hyperbolic tangent of the parameter.

**x**

The parameter.

<a id="atomicAdd"></a>

### .atomicAdd( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Increments the value stored in the atomic variable.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicAnd"></a>

### .atomicAnd( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores in an atomic variable the bitwise AND of its value with a parameter.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicFunc"></a>

### .atomicFunc( method : string, pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

TSL function for appending an atomic function call into the programmatic flow of a compute shader.

**method**

The signature of the atomic function to construct.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicLoad"></a>

### .atomicLoad( pointerNode : Node ) : AtomicFunctionNode

Loads the value stored in the atomic variable.

**pointerNode**

An atomic variable or element of an atomic buffer.

<a id="atomicMax"></a>

### .atomicMax( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores in an atomic variable the maximum between its current value and a parameter.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicMin"></a>

### .atomicMin( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores in an atomic variable the minimum between its current value and a parameter.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicNode"></a>

### .atomicNode( method : string, pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

TSL function for creating an atomic function node.

**method**

The signature of the atomic function to construct.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicOr"></a>

### .atomicOr( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores in an atomic variable the bitwise OR of its value with a parameter.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicStore"></a>

### .atomicStore( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores a value in the atomic variable.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicSub"></a>

### .atomicSub( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Decrements the value stored in the atomic variable.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="atomicXor"></a>

### .atomicXor( pointerNode : Node, valueNode : Node ) : AtomicFunctionNode

Stores in an atomic variable the bitwise XOR of its value with a parameter.

**pointerNode**

An atomic variable or element of an atomic buffer.

**valueNode**

The value that mutates the atomic variable.

<a id="attribute"></a>

### .attribute( name : string, nodeType : string ) : AttributeNode

TSL function for creating an attribute node.

**name**

The name of the attribute.

**nodeType**

The node type.

Default is `null`.

<a id="attributeArray"></a>

### .attributeArray( count : number | TypedArray, type : string | Struct ) : StorageBufferNode

TSL function for creating a storage buffer node with a configured `StorageBufferAttribute`.

**count**

The data count. It is also valid to pass a typed array as an argument.

**type**

The data type.

Default is `'float'`.

<a id="barrelMask"></a>

### .barrelMask( coord : Node.<vec2> ) : Node.<float>

Checks if UV coordinates are inside the valid 0-1 range. Useful for masking areas inside the distorted screen.

**coord**

The UV coordinates to check.

**Returns:** 1.0 if inside bounds, 0.0 if outside.

<a id="barrelUV"></a>

### .barrelUV( curvature : Node.<float>, coord : Node.<vec2> ) : Node.<vec2>

Creates barrel-distorted UV coordinates. The center of the screen appears to bulge outward (convex distortion).

**curvature**

The amount of curvature (0 = flat, 0.5 = very curved).

Default is `0.1`.

**coord**

The input UV coordinates.

Default is `uv()`.

**Returns:** The distorted UV coordinates.

<a id="barrier"></a>

### .barrier( scope : string ) : BarrierNode

TSL function for creating a barrier node.

**scope**

The scope defines the behavior of the node..

<a id="batch"></a>

### .batch( batchMesh : BatchedMesh )

TSL function representing the vertex shader batching setup. Applies the batch transformation matrix to positionLocal, normalLocal, and tangentLocal. Also assigns the batch color if a color texture is present.

**batchMesh**

The batched mesh.

<a id="bentNormalView"></a>

### .bentNormalView() : Node.<vec3>

TSL function for computing bent normals.

**Returns:** Bent normals.

<a id="bilateralBlur"></a>

### .bilateralBlur( node : Node.<vec4>, directionNode : Node.<(vec2|float)>, sigma : number, sigmaColor : number ) : BilateralBlurNode

TSL function for creating a bilateral blur node for post processing.

Bilateral blur smooths an image while preserving sharp edges by considering both spatial distance and color/intensity differences between pixels.

**node**

The node that represents the input of the effect.

**directionNode**

Defines the direction and radius of the blur.

**sigma**

Controls the spatial kernel of the blur filter. Higher values mean a wider blur radius.

**sigmaColor**

Controls the intensity kernel. Higher values allow more color difference to be blurred together.

<a id="billboarding"></a>

### .billboarding( config : Object ) : Node.<vec3>

This can be used to achieve a billboarding behavior for flat meshes. That means they are oriented always towards the camera.

```js
material.vertexNode = billboarding();
```

**config**

The configuration object.

**position**

Can be used to define the billboard center position directly. When null, the center is derived automatically from `positionWorld`.

Default is `null`.

**horizontal**

Whether to follow the camera rotation horizontally or not.

Default is `true`.

**vertical**

Whether to follow the camera rotation vertically or not.

Default is `false`.

**horizontalRotation**

Whether to rotate around the Y axis to face the camera.

Default is `false`.

**Returns:** The updated vertex position in clip space.

<a id="bitAnd"></a>

### .bitAnd( a : Node, b : Node ) : OperatorNode

Performs bitwise AND on two nodes.

**a**

The first input.

**b**

The second input.

<a id="bitNot"></a>

### .bitNot( a : Node, b : Node ) : OperatorNode

Performs bitwise NOT on a node.

**a**

The first input.

**b**

The second input.

<a id="bitOr"></a>

### .bitOr( a : Node, b : Node ) : OperatorNode

Performs bitwise OR on two nodes.

**a**

The first input.

**b**

The second input.

<a id="bitXor"></a>

### .bitXor( a : Node, b : Node ) : OperatorNode

Performs bitwise XOR on two nodes.

**a**

The first input.

**b**

The second input.

<a id="bitcast"></a>

### .bitcast( x : Node | number, y : string ) : Node

Reinterpret the bit representation of a value in one type as a value in another type.

**x**

The parameter.

**y**

The new type.

<a id="bleach"></a>

### .bleach( color : Node.<vec4>, opacity : Node.<float> ) : Node.<vec4>

Applies a bleach bypass effect to the given color node.

**color**

The color node to apply the sepia for.

**opacity**

Influences how strong the effect is blended with the original color.

Default is `1`.

**Returns:** The updated color node.

<a id="blendBurn"></a>

### .blendBurn( base : Node.<vec3>, blend : Node.<vec3> ) : Node.<vec3>

Represents a "Color Burn" blend mode.

It's designed to darken the base layer's colors based on the color of the blend layer. It significantly increases the contrast of the base layer, making the colors more vibrant and saturated. The darker the color in the blend layer, the stronger the darkening and contrast effect on the base layer.

**base**

The base color.

**blend**

The blend color. A white (#ffffff) blend color does not alter the base color.

**Returns:** The result.

<a id="blendColor"></a>

### .blendColor( base : Node.<vec4>, blend : Node.<vec4> ) : Node.<vec4>

This function blends two color based on their alpha values by replicating the behavior of `THREE.NormalBlending`. It assumes both input colors have non-premultiplied alpha.

**base**

The base color.

**blend**

The blend color

**Returns:** The result.

<a id="blendDodge"></a>

### .blendDodge( base : Node.<vec3>, blend : Node.<vec3> ) : Node.<vec3>

Represents a "Color Dodge" blend mode.

It's designed to lighten the base layer's colors based on the color of the blend layer. It significantly increases the brightness of the base layer, making the colors lighter and more vibrant. The brighter the color in the blend layer, the stronger the lightening and contrast effect on the base layer.

**base**

The base color.

**blend**

The blend color. A black (#000000) blend color does not alter the base color.

**Returns:** The result.

<a id="blendOverlay"></a>

### .blendOverlay( base : Node.<vec3>, blend : Node.<vec3> ) : Node.<vec3>

Represents a "Overlay" blend mode.

It's designed to increase the contrast of the base layer based on the color of the blend layer. It amplifies the existing colors and contrast in the base layer, making lighter areas lighter and darker areas darker. The color of the blend layer significantly influences the resulting contrast and color shift in the base layer.

**base**

The base color.

**blend**

The blend color

**Returns:** The result.

<a id="blendScreen"></a>

### .blendScreen( base : Node.<vec3>, blend : Node.<vec3> ) : Node.<vec3>

Represents a "Screen" blend mode.

Similar to `blendDodge()`, this mode also lightens the base layer's colors based on the color of the blend layer. The "Screen" blend mode is better for general brightening whereas the "Dodge" results in more subtle and nuanced effects.

**base**

The base color.

**blend**

The blend color. A black (#000000) blend color does not alter the base color.

**Returns:** The result.

<a id="bloom"></a>

### .bloom( node : Node.<vec4>, strength : number, radius : number, threshold : number ) : BloomNode

TSL function for creating a bloom effect.

**node**

The node that represents the input of the effect.

**strength**

The strength of the bloom.

Default is `1`.

**radius**

The radius of the bloom.

Default is `0`.

**threshold**

The luminance threshold limits which bright areas contribute to the bloom effect.

Default is `0`.

<a id="boxBlur"></a>

### .boxBlur( textureNode : Node.<vec4>, options : Object ) : Node.<vec4>

Applies a box blur effect to the given texture node.

Compared to Gaussian blur, box blur produces a more blocky result but with better performance when correctly configured. It is intended for mobile devices or performance restricted use cases where Gaussian is too heavy.

The (kernel) `size` parameter should be small (1, 2 or 3) since it determines the number of samples based on (size \* 2 + 1)^2. This implementation uses a single pass approach so the kernel is not applied as a separable filter. That means larger kernels won't perform well. Use Gaussian instead if you need a more high-quality blur.

To produce wider blurs, increase the `separation` parameter instead which has no influence on the performance.

Reference: [https://github.com/lettier/3d-game-shaders-for-beginners/blob/master/demonstration/shaders/fragment/box-blur.frag](https://github.com/lettier/3d-game-shaders-for-beginners/blob/master/demonstration/shaders/fragment/box-blur.frag).

**textureNode**

The texture node that should be blurred.

**options**

Additional options for the hash blur effect.

Default is `{}`.

**size**

Controls the blur's kernel. For performant results, the range should within \[1, 3\].

Default is `int(1)`.

**separation**

Spreads out the blur without having to sample additional fragments. Ranges from \[1, Infinity\].

Default is `int(1)`.

**premultipliedAlpha**

Whether to use premultiplied alpha for the blur effect.

Default is `false`.

**Returns:** The blurred texture node.

<a id="buffer"></a>

### .buffer( value : Array.<number>, type : string, count : number ) : BufferNode

TSL function for creating a buffer node.

**value**

Array-like buffer data.

**type**

The data type of a buffer element.

**count**

The count of buffer elements.

<a id="bufferAttribute"></a>

### .bufferAttribute( array : BufferAttribute | InterleavedBuffer | TypedArray, type : string, stride : number, offset : number ) : BufferAttributeNode | Node

TSL function for creating a buffer attribute node.

**array**

The attribute data.

**type**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**stride**

The buffer stride.

Default is `0`.

**offset**

The buffer offset.

Default is `0`.

<a id="builtin"></a>

### .builtin( name : string ) : BuiltinNode

TSL function for creating a builtin node.

**name**

The name of the built-in shader variable.

<a id="builtinAOContext"></a>

### .builtinAOContext( aoNode : Node, node : Node ) : ContextNode

TSL function for defining a built-in ambient occlusion context for a given node.

**aoNode**

The ambient occlusion value node to apply.

**node**

The node whose context should be modified.

Default is `null`.

<a id="builtinGIContext"></a>

### .builtinGIContext( aoNode : Node.<float>, giNode : Node.<vec3>, node : Node ) : ContextNode

TSL function for defining a built-in global illumination context for a given node. The AO node modulates the indirect lighting of the materials, the GI node is added to their irradiance without being modulated by the AO since it already accounts for occlusion.

**aoNode**

The ambient occlusion value node to apply.

**giNode**

The indirect diffuse irradiance node to add.

**node**

The node whose context should be modified.

Default is `null`.

<a id="builtinShadowContext"></a>

### .builtinShadowContext( shadowNode : ShadowNode, light : Light, node : Node ) : ContextNode

TSL function for defining a built-in shadow context for a given node.

**shadowNode**

The shadow node representing the light's shadow.

**light**

The light associated with the shadow.

**node**

The node whose context should be modified.

Default is `null`.

<a id="bumpMap"></a>

### .bumpMap( textureNode : Node.<float>, scaleNode : Node.<float>, normalNode : Node.<vec3> ) : BumpMapNode

TSL function for creating a bump map node.

**textureNode**

Represents the bump map data.

**scaleNode**

Controls the intensity of the bump effect.

Default is `null`.

**normalNode**

The view-space normal to perturb.

Default is `normalView`.

<a id="bypass"></a>

### .bypass( outputNode : Node, callNode : Node ) : BypassNode

TSL function for creating a bypass node.

**outputNode**

The output node.

**callNode**

The call node.

<a id="cache"></a>

### .cache( node : Node, parent : boolean ) : IsolateNode

TSL function for creating a cache node.

**node**

The node that should be cached.

**parent**

Whether this node refers to a shared parent cache or not.

Default is `true`.

**Deprecated:** Yes

<a id="cbrt"></a>

### .cbrt( a : Node | number ) : Node

Returns the cube root of a number.

**a**

The first parameter.

<a id="cdl"></a>

### .cdl( color : Node.<vec4>, slope : Node.<vec3>, offset : Node.<vec3>, power : Node.<vec3>, saturation : Node.<float>, luminanceCoefficients : Node.<vec3> ) : Node.<vec4>

Color Decision List (CDL) v1.2

Compact representation of color grading information, defined by slope, offset, power, and saturation. The CDL should be typically be given input in a log space (such as LogC, ACEScc, or AgX Log), and will return output in the same space. Output may require clamping >=0.

**color**

Input (-Infinity < input < +Infinity)

**slope**

Slope (0 ≤ slope < +Infinity)

**offset**

Offset (-Infinity < offset < +Infinity; typically -1 < offset < 1)

**power**

Power (0 < power < +Infinity)

**saturation**

Saturation (0 ≤ saturation < +Infinity; typically 0 ≤ saturation < 4)

**luminanceCoefficients**

Luminance coefficients for saturation term, typically Rec. 709

**Returns:**

Output, -Infinity < output < +Infinity

References:

*   ASC CDL v1.2
*   [https://blender.stackexchange.com/a/55239/43930](https://blender.stackexchange.com/a/55239/43930)
*   [https://docs.acescentral.com/specifications/acescc/](https://docs.acescentral.com/specifications/acescc/)

<a id="ceil"></a>

### .ceil( x : Node | number ) : Node

Finds the nearest integer that is greater than or equal to the parameter.

**x**

The parameter.

<a id="checker"></a>

### .checker( coord : Node.<vec2> ) : Node.<float>

Creates a 2x2 checkerboard pattern that can be used as procedural texture data.

**coord**

The uv coordinates.

**Returns:** The result data.

<a id="chromaticAberration"></a>

### .chromaticAberration( node : Node.<vec4>, strength : Node | number, center : Node | Vector2, scale : Node | number ) : ChromaticAberrationNode

TSL function for creating a chromatic aberration node for post processing.

**node**

The node that represents the input of the effect.

**strength**

The strength of the chromatic aberration effect as a node or value.

Default is `1.0`.

**center**

The center point of the effect as a node or value. If null, uses screen center (0.5, 0.5).

Default is `null`.

**scale**

The scale factor for stepped scaling from center as a node or value.

Default is `1.1`.

<a id="cineonToneMapping"></a>

### .cineonToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

Cineon tone mapping.

Reference: [http://filmicworlds.com/blog/filmic-tonemapping-operators/](http://filmicworlds.com/blog/filmic-tonemapping-operators/)

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="circle"></a>

### .circle( scale : Node.<float>, softness : Node.<float>, coord : Node.<vec2> ) : Node.<float>

Returns a radial gradient from center (white) to edges (black). Useful for masking effects based on distance from center.

**scale**

Controls the size of the gradient (0 = all black, 1 = full circle).

Default is `1.0`.

**softness**

Controls the edge softness (0 = hard edge, 1 = soft gradient).

Default is `0.5`.

**coord**

The input UV coordinates.

Default is `uv()`.

**Returns:** 1.0 at center, 0.0 at edges.

<a id="clamp"></a>

### .clamp( value : Node | number, low : Node | number, high : Node | number ) : Node

Constrains a value to lie between two further values.

**value**

The value to constrain.

**low**

The lower bound.

Default is `0`.

**high**

The upper bound.

Default is `1`.

<a id="clipping"></a>

### .clipping() : ClippingNode

TSL function for setting up the default clipping logic.

<a id="clippingAlpha"></a>

### .clippingAlpha() : ClippingNode

TSL function for setting up alpha to coverage.

<a id="clusteredLights"></a>

### .clusteredLights( maxLights : number, tileSize : number, zSlices : number, maxLightsPerCluster : number ) : ClusteredLightsNode

TSL function that creates a clustered lights node.

**maxLights**

Maximum number of point and spot lights.

Default is `1024`.

**tileSize**

Screen tile size in pixels.

Default is `32`.

**zSlices**

Depth slice count.

Default is `24`.

**maxLightsPerCluster**

Per-cluster light-list capacity.

Default is `64`.

**Returns:** The clustered lights node.

<a id="code"></a>

### .code( code : string, includes : Array.<Node>, language : 'js' | 'wgsl' | 'glsl' ) : CodeNode

TSL function for creating a code node.

**code**

The native code.

**includes**

An array of includes.

Default is `[]`.

**language**

The used language.

Default is `''`.

<a id="colorBleeding"></a>

### .colorBleeding( color : Node, amount : Node.<float> ) : Node.<vec3>

Applies color bleeding effect to simulate horizontal color smearing. Simulates the analog signal bleeding in CRT displays where colors "leak" into adjacent pixels horizontally.

**color**

The input texture node.

**amount**

The amount of color bleeding (0-0.01).

Default is `0.002`.

**Returns:** The color with bleeding effect applied.

<a id="colorSpaceToWorking"></a>

### .colorSpaceToWorking( node : Node, sourceColorSpace : string ) : ColorSpaceNode

TSL function for converting a given color node from the given color space to the current working color space.

**node**

Represents the node to convert.

**sourceColorSpace**

The source color space.

<a id="colorToDirection"></a>

### .colorToDirection( node : Node.<vec3> ) : Node.<vec3>

**node**

The color to unpack.

**Deprecated:** since r185. Use [unpackRGBToNormal](#unpackRGBToNormal) instead.

<a id="compute"></a>

### .compute( node : Node, count : number | Array.<number>, workgroupSize : Array.<number> ) : ComputeNode

TSL function for creating a compute node.

**node**

The TSL logic for the compute shader.

**count**

The compute count or dispatch size.

**workgroupSize**

The workgroup size.

Default is `[64]`.

**Returns:** ,

<a id="computeBuiltin"></a>

### .computeBuiltin( name : string, nodeType : string ) : ComputeBuiltinNode

TSL function for creating a compute builtin node.

**name**

The built-in name.

**nodeType**

The node type.

<a id="computeKernel"></a>

### .computeKernel( node : Node, workgroupSize : Array.<number> ) : ComputeNode

TSL function for creating a compute kernel node.

**node**

The TSL logic for the compute shader.

**workgroupSize**

The workgroup size.

Default is `[64]`.

<a id="computeSkinning"></a>

### .computeSkinning( skinnedMesh : SkinnedMesh, toPosition : Node.<vec3> ) : Node.<vec3>

TSL function that computes skeletal animation for custom compute passes.

**skinnedMesh**

The skinned mesh.

**toPosition**

The target position node to assign.

Default is `null`.

**Returns:** The computed skinned position node.

<a id="context"></a>

### .context( nodeOrValue : Node | Object, value : Object ) : ContextNode

TSL function for creating a context node.

**nodeOrValue**

The node whose context should be modified or the modified context data.

Default is `{}`.

**value**

The modified context data.

Default is `{}`.

<a id="convertColorSpace"></a>

### .convertColorSpace( node : Node, sourceColorSpace : string, targetColorSpace : string ) : ColorSpaceNode

TSL function for converting a given color node from one color space to another one.

**node**

Represents the node to convert.

**sourceColorSpace**

The source color space.

**targetColorSpace**

The target color space.

<a id="convertToTexture"></a>

### .convertToTexture( node : Node, width : number, height : number, options : Object ) : RTTNode

TSL function for converting nodes to textures nodes.

**node**

The node to render a texture with.

**width**

The width of the internal render target. If no width is applied, the render target is automatically resized.

Default is `null`.

**height**

The height of the internal render target.

Default is `null`.

**options**

The options for the internal render target.

Default is `{}`.

**type**

The texture type.

Default is `HalfFloatType`.

**autoUpdate**

Whether the texture should automatically be updated or not.

Default is `true`.

**resolutionScale**

The resolution scale.

Default is `1`.

<a id="cos"></a>

### .cos( x : Node | number ) : Node

Returns the cosine of the parameter.

**x**

The parameter.

<a id="cosh"></a>

### .cosh( x : Node | number ) : Node

Returns the hyperbolic cosine of the parameter.

**x**

The parameter.

<a id="countLeadingZeros"></a>

### .countLeadingZeros( x : Node | number ) : Node

Finds the number of consecutive 0 bits starting from the most significant bit of the input value.

Can only be used with [WebGPURenderer](WebGPURenderer.md) and a WebGPU backend.

**x**

The input value.

<a id="countOneBits"></a>

### .countOneBits() : Node

Finds the number of '1' bits set in the input value

Can only be used with [WebGPURenderer](WebGPURenderer.md) and a WebGPU backend.

<a id="countTrailingZeros"></a>

### .countTrailingZeros( x : Node | number ) : Node

Finds the number of consecutive 0 bits from the least significant bit of the input value, which is also the index of the least significant bit of the input value.

Can only be used with [WebGPURenderer](WebGPURenderer.md) and a WebGPU backend.

**x**

The input value.

<a id="createVar"></a>

### .createVar( node : Node, name : string ) : VarNode

TSL function for creating a var node.

**node**

The node for which a variable should be created.

**name**

The name of the variable in the shader.

<a id="cross"></a>

### .cross( x : Node.<(vec2|vec3)>, y : Node.<(vec2|vec3)> ) : Node.<(float|vec3)>

Calculates the cross product of two vectors.

**x**

The first vector.

**y**

The second vector.

<a id="cubeMapNode"></a>

### .cubeMapNode( envNode : Node ) : CubeMapNode

TSL function for creating a cube map node.

**envNode**

The node representing the environment map.

<a id="cubeTexture"></a>

### .cubeTexture( value : CubeTexture | CubeTextureNode, uvNode : Node.<vec3>, levelNode : Node.<int>, biasNode : Node.<float> ) : CubeTextureNode

TSL function for creating a cube texture uniform node.

**value**

The cube texture.

Default is `EmptyTexture`.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="cubeTextureBase"></a>

### .cubeTextureBase( value : CubeTexture, uvNode : Node.<vec3>, levelNode : Node.<int>, biasNode : Node.<float> ) : CubeTextureNode

TSL function for creating a cube texture node.

**value**

The cube texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="curlNoise"></a>

### .curlNoise( p : Node.<vec3> ) : Node.<vec3>

3D Curl noise in TSL. Generates a divergence-free vector field from simplex noise.

**p**

Input coordinate vector.

**Returns:** Curl noise vector.

<a id="dFdx"></a>

### .dFdx( x : Node | number ) : Node

Returns the partial derivative of the parameter with respect to x.

**x**

The parameter.

<a id="dFdy"></a>

### .dFdy( x : Node | number ) : Node

Returns the partial derivative of the parameter with respect to y.

**x**

The parameter.

<a id="debug"></a>

### .debug( node : Node, callback : function ) : DebugNode

TSL function for creating a debug node.

**node**

The node to debug.

**callback**

Optional callback function to handle the debug output.

Default is `null`.

<a id="decrement"></a>

### .decrement( a : Node ) : OperatorNode

Decrements a node by 1 and returns the previous value.

**a**

The node to decrement.

<a id="decrementBefore"></a>

### .decrementBefore( a : Node ) : OperatorNode

Decrements a node by 1.

**a**

The node to decrement.

<a id="degrees"></a>

### .degrees( x : Node | number ) : Node

Convert a quantity in radians to degrees.

**x**

The input in radians.

<a id="denoise"></a>

### .denoise( node : Node, depthNode : Node.<float>, normalNode : Node.<vec3>, camera : Camera ) : DenoiseNode

TSL function for creating a denoise effect.

**node**

The node that represents the input of the effect (e.g. AO).

**depthNode**

A node that represents the scene's depth.

**normalNode**

A node that represents the scene's normals.

**camera**

The camera the scene is rendered with.

<a id="densityFogFactor"></a>

### .densityFogFactor( density : Node )

Represents an exponential squared fog. This type of fog gives a clear view near the camera and a faster than exponentially densening fog farther from the camera.

**density**

Defines the fog density.

<a id="depthAwareBlur"></a>

### .depthAwareBlur( inputNode : Node.<vec4>, depthNode : Node.<float>, directionNode : Node.<vec2>, camera : Camera, sharpness : Node.<float> | number, radius : Node.<float> | number ) : Node.<float>

Applies one pass of a separable, depth-aware (bilateral) blur to a screen-space signal.

The spatial term is a fixed 5-tap gaussian along `directionNode`; the edge-stopping term rejects neighbours whose view-space depth differs from the center, so the signal is smoothed across surfaces but not across silhouettes. Depth rejection is measured relative to `radius`, which keeps it scale invariant. Run it twice (horizontal then vertical) for a full separable blur. Handy for denoising a half-resolution effect such as ambient occlusion.

**inputNode**

The texture node to blur; its red channel is filtered.

**depthNode**

The scene depth texture node.

**directionNode**

One texel step along the blur axis, e.g. `vec2( 1 / width, 0 )`.

**camera**

The camera the scene is rendered with.

**sharpness**

How strongly a depth difference rejects a neighbour.

Default is `2`.

**radius**

The world-space scale the depth rejection is relative to.

Default is `1`.

**Returns:** The blurred value.

<a id="depthBase"></a>

### .depthBase( value : Node.<float> ) : ViewportDepthNode.<float>

TSL function for defining a value for the current fragment's depth.

**value**

The depth value to set.

<a id="depthPass"></a>

### .depthPass( scene : Scene, camera : Camera, options : Object ) : PassNode

TSL function for creating a depth pass node.

**scene**

A reference to the scene.

**camera**

A reference to the camera.

**options**

Options for the internal render target.

<a id="determinant"></a>

### .determinant( x : Node.<(mat2|mat3|mat4)> ) : Node.<float>

Returns the determinant of a matrix.

**x**

The parameter.

<a id="difference"></a>

### .difference( x : Node | number, y : Node | number ) : Node

Calculates the absolute difference between two values.

**x**

The first parameter.

**y**

The second parameter.

<a id="directionToColor"></a>

### .directionToColor( node : Node.<vec3> ) : Node.<vec3>

**node**

The direction to pack.

**Deprecated:** since r185. Use [packNormalToRGB](#packNormalToRGB) instead.

<a id="directionToFaceDirection"></a>

### .directionToFaceDirection( vector : Node.<vec3> ) : Node.<vec3>

Negates a vector if the rendering occurs on the back side of a face, based on the material's side configuration.

*   If the material's side is `BackSide`, the vector is inverted (negated).
*   If the material's side is `DoubleSide`, the vector is multiplied by `faceDirection` (negated only for back-facing fragments).
*   If the material's side is `FrontSide` (default), the vector remains unchanged.

**vector**

The vector to convert.

**Deprecated:** since r185. Use [negateOnBackSide](#negateOnBackSide) instead.

**Returns:** The converted vector.

<a id="distance"></a>

### .distance( x : Node.<(vec2|vec3|vec4)>, y : Node.<(vec2|vec3|vec4)> ) : Node.<float>

Calculates the distance between two points.

**x**

The first point.

**y**

The second point.

<a id="div"></a>

### .div( a : Node, b : Node, …params : Node ) : OperatorNode

Returns the division of two or more value.

**a**

The first input.

**b**

The second input.

**params**

Additional input parameters.

<a id="dof"></a>

### .dof( node : Node.<vec4>, viewZNode : Node.<float>, focusDistance : Node.<float> | number, focalLength : Node.<float> | number, bokehScale : Node.<float> | number ) : DepthOfFieldNode

TSL function for creating a depth-of-field effect (DOF) for post processing.

**node**

The node that represents the input of the effect.

**viewZNode**

Represents the viewZ depth values of the scene.

**focusDistance**

Defines the effect's focus which is the distance along the camera's look direction in world units.

**focalLength**

How far an object can be from the focal plane before it goes completely out-of-focus in world units.

**bokehScale**

A unitless value for artistic purposes to adjust the size of the bokeh.

<a id="dot"></a>

### .dot( x : Node.<(vec2|vec3|vec4)>, y : Node.<(vec2|vec3|vec4)> ) : Node.<float>

Calculates the dot product of two vectors.

**x**

The first vector.

**y**

The second vector.

<a id="dot4I8Packed"></a>

### .dot4I8Packed( a : Node.<uint>, b : Node.<uint> ) : Node.<int>

Computes the dot product of four signed 8-bit integer components packed into each input.

**a**

The first packed signed integer vector.

**b**

The second packed signed integer vector.

**Returns:** The dot product.

<a id="dot4U8Packed"></a>

### .dot4U8Packed( a : Node.<uint>, b : Node.<uint> ) : Node.<uint>

Computes the dot product of four unsigned 8-bit integer components packed into each input.

**a**

The first packed unsigned integer vector.

**b**

The second packed unsigned integer vector.

**Returns:** The dot product.

<a id="dotScreen"></a>

### .dotScreen( node : Node.<vec4>, angle : number | Node.<float>, scale : number | Node.<float> ) : DotScreenNode

TSL function for creating a dot-screen node for post processing.

**node**

The node that represents the input of the effect.

**angle**

The rotation of the effect in radians.

Default is `1.57`.

**scale**

The scale of the effect. A higher value means smaller dots.

Default is `1`.

<a id="dynamicBufferAttribute"></a>

### .dynamicBufferAttribute( array : BufferAttribute | InterleavedBuffer | TypedArray, type : string, stride : number, offset : number ) : BufferAttributeNode | Node

TSL function for creating a buffer attribute node but with dynamic draw usage. Use this function if attribute data are updated per frame.

**array**

The attribute data.

**type**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**stride**

The buffer stride.

Default is `0`.

**offset**

The buffer offset.

Default is `0`.

<a id="dynamicLights"></a>

### .dynamicLights( options : Object ) : DynamicLightsNode

TSL function that creates a dynamic lights node.

**options**

Dynamic lighting configuration.

Default is `{}`.

**Returns:** The created dynamic lights node.

<a id="equal"></a>

### .equal( a : Node, b : Node ) : OperatorNode

Checks if two nodes are equal.

**a**

The first input.

**b**

The second input.

<a id="equirectDirection"></a>

### .equirectDirection( uv : Node.<vec2> ) : Node.<vec3>

TSL function for creating an equirect direction node.

Can be used to compute a direction vector from the given equirectangular UV coordinates.

**uv**

The equirectangular UV coordinates.

Default is `UV()`.

**Returns:** The computed direction vector.

<a id="equirectUV"></a>

### .equirectUV( direction : Node.<vec3> ) : Node.<vec2>

TSL function for creating an equirect uv node.

Can be used to compute texture coordinates for projecting an equirectangular texture onto a mesh for using it as the scene's background.

```js
scene.backgroundNode = texture( equirectTexture, equirectUV() );
```

**direction**

A direction vector for sampling which is by default `positionWorldDirection`.

Default is `positionWorldDirection`.

<a id="exp"></a>

### .exp( x : Node | number ) : Node

Returns the natural exponentiation of the parameter.

**x**

The parameter.

<a id="exp2"></a>

### .exp2( x : Node | number ) : Node

Returns 2 raised to the power of the parameter.

**x**

The parameter.

<a id="exponentialHeightFogFactor"></a>

### .exponentialHeightFogFactor( density : Node, height : Node )

Constructs a new height fog factor node. This fog factor requires a Y-up coordinate system.

**density**

Defines the fog density.

**height**

The height threshold in world space. Everything below this y-coordinate is affected by fog.

<a id="expression"></a>

### .expression( snippet : string, nodeType : string ) : ExpressionNode

TSL function for creating an expression node.

**snippet**

The native code snippet.

**nodeType**

The node type.

Default is `'void'`.

<a id="faceForward"></a>

### .faceForward( N : Node.<(vec2|vec3|vec4)>, I : Node.<(vec2|vec3|vec4)>, Nref : Node.<(vec2|vec3|vec4)> ) : Node.<(vec2|vec3|vec4)>

Returns a vector pointing in the same direction as another.

**N**

The vector to orient.

**I**

The incident vector.

**Nref**

The reference vector.

<a id="film"></a>

### .film( inputNode : Node.<vec4>, intensityNode : Node.<float>, uvNode : Node.<vec2> ) : FilmNode

TSL function for creating a film node for post processing.

**inputNode**

The node that represents the input of the effect.

**intensityNode**

A node that represents the effect's intensity.

Default is `null`.

**uvNode**

A node that allows to pass custom (e.g. animated) uv data.

Default is `null`.

<a id="floatBitsToInt"></a>

### .floatBitsToInt( value : Node.<float> ) : BitcastNode

Bitcasts a float or a vector of floats to a corresponding integer type with the same element size.

**value**

The float or vector of floats to bitcast.

<a id="floatBitsToUint"></a>

### .floatBitsToUint( value : Node.<float> ) : BitcastNode

Bitcasts a float or a vector of floats to a corresponding unsigned integer type with the same element size.

**value**

The float or vector of floats to bitcast.

<a id="floor"></a>

### .floor( x : Node | number ) : Node

Finds the nearest integer less than or equal to the parameter.

**x**

The parameter.

<a id="fog"></a>

### .fog( color : Node, factor : Node )

This class can be used to configure a fog for the scene. Nodes of this type are assigned to `Scene.fogNode`.

**color**

Defines the color of the fog.

**factor**

Defines how the fog is factored in the scene.

<a id="fract"></a>

### .fract( x : Node | number ) : Node

Computes the fractional part of the parameter.

**x**

The parameter.

<a id="fsr1"></a>

### .fsr1( node : Node.<vec4>, sharpness : number | Node.<float>, denoise : boolean | Node.<bool> ) : FSR1Node

TSL function for creating an FSR 1 node for post processing.

**node**

The node that represents the input of the effect.

**sharpness**

RCAS sharpening strength. 0 = maximum, 2 = none.

Default is `0.2`.

**denoise**

Whether to attenuate RCAS sharpening in noisy areas.

Default is `false`.

<a id="fwidth"></a>

### .fwidth( x : Node | number ) : Node

Returns the sum of the absolute derivatives in x and y.

**x**

The parameter.

<a id="fxaa"></a>

### .fxaa( node : Node.<vec4> ) : FXAANode

TSL function for creating a FXAA node for anti-aliasing via post processing.

**node**

The node that represents the input of the effect.

<a id="gain"></a>

### .gain( x : Node.<float>, k : Node.<float> ) : Node.<float>

A function that remaps the `[0,1]` interval into the `[0,1]` interval. Expands the sides and compresses the center, and keeps `0.5` mapped to `0.5`. Reference: [https://iquilezles.org/articles/functions/](https://iquilezles.org/articles/functions/).

**x**

The value to remap.

**k**

`k=1` is the identity curve,`k<1` produces the classic `gain()` shape, and `k>1` produces "s" shaped curves.

**Returns:** The remapped value.

<a id="gaussianBlur"></a>

### .gaussianBlur( node : Node.<vec4>, directionNode : Node.<(vec2|float)>, sigma : number, options : Object ) : GaussianBlurNode

TSL function for creating a gaussian blur node for post processing.

**node**

The node that represents the input of the effect.

**directionNode**

Defines the direction and radius of the blur.

**sigma**

Controls the kernel of the blur filter. Higher values mean a wider blur radius.

**options**

Additional options for the gaussian blur effect.

Default is `{}`.

**premultipliedAlpha**

Whether to use premultiplied alpha for the blur effect.

Default is `false`.

**resolutionScale**

The resolution of the effect. 0.5 means half the resolution of the texture node.

Default is `1`.

<a id="getNormalFromDepth"></a>

### .getNormalFromDepth( uv : Node.<vec2>, depthTexture : DepthTexture, projectionMatrixInverse : Node.<mat4> ) : Node.<vec3>

Computes a normal vector based on depth data. Can be used as a fallback when no normal render target is available or if flat surface normals are required.

**uv**

The texture coordinate.

**depthTexture**

The depth texture.

**projectionMatrixInverse**

The camera's inverse projection matrix.

**Returns:** The computed normal vector.

<a id="getParallaxCorrectNormal"></a>

### .getParallaxCorrectNormal( normal : Node.<vec3>, cubeSize : Node.<vec3>, cubePos : Node.<vec3> ) : Node.<vec3>

This computes a parallax corrected normal which is used for box-projected cube mapping (BPCEM).

Reference: [https://devlog-martinsh.blogspot.com/2011/09/box-projected-cube-environment-mapping.html](https://devlog-martinsh.blogspot.com/2011/09/box-projected-cube-environment-mapping.html)

```js
const uvNode = getParallaxCorrectNormal( reflectVector, vec3( 200, 100, 100 ), vec3( 0, - 50, 0 ) );
material.envNode = pmremTexture( renderTarget.texture, uvNode );
```

**normal**

The normal to correct.

**cubeSize**

The cube size should reflect the size of the environment (BPCEM is usually applied in closed environments like rooms).

**cubePos**

The cube position.

**Returns:** The parallax corrected normal.

<a id="getScreenPosition"></a>

### .getScreenPosition( viewPosition : Node.<vec3>, projectionMatrix : Node.<mat4> ) : Node.<vec2>

Computes a screen position expressed as uv coordinates based on a fragment's position in view space and the camera's projection matrix

**viewPosition**

The fragments position in view space.

**projectionMatrix**

The camera's projection matrix.

**Returns:** The fragment's screen position expressed as uv coordinates.

<a id="getScreenPositionFromClip"></a>

### .getScreenPositionFromClip( clipPosition : Node.<vec4> ) : Node.<vec2>

Converts a clip-space position into a screen position expressed as uv coordinates.

**clipPosition**

The position in clip space.

**Returns:** The screen position expressed as uv coordinates.

<a id="getViewPosition"></a>

### .getViewPosition( screenPosition : Node.<vec2>, depth : Node.<float>, projectionMatrixInverse : Node.<mat4> ) : Node.<vec3>

Computes a position in view space based on a fragment's screen position expressed as uv coordinates, the fragments depth value and the camera's inverse projection matrix.

**screenPosition**

The fragment's screen position expressed as uv coordinates.

**depth**

The fragment's depth value.

**projectionMatrixInverse**

The camera's inverse projection matrix.

**Returns:** The fragments position in view space.

<a id="glsl"></a>

### .glsl( src : string, includes : Array.<Node> ) : CodeNode

TSL function for creating a GLSL code node.

**src**

The native code.

**includes**

An array of includes.

<a id="godrays"></a>

### .godrays( depthNode : TextureNode, camera : Camera, light : DirectionalLight | PointLight ) : GodraysNode

TSL function for creating a Godrays effect.

**depthNode**

A texture node that represents the scene's depth.

**camera**

The camera the scene is rendered with.

**light**

The light the godrays are rendered for.

<a id="grayscale"></a>

### .grayscale( color : Node.<vec3>, luminanceCoefficients : Node.<vec3> ) : Node.<float>

Computes a grayscale value for the given RGB color value.

**color**

The color value to compute the grayscale for.

**luminanceCoefficients**

The luminance coefficients. By default predefined values of the current working color space are used.

**Returns:** The grayscale value.

<a id="greaterThan"></a>

### .greaterThan( a : Node, b : Node ) : OperatorNode

Checks if the first node is greater than the second.

**a**

The first input.

**b**

The second input.

<a id="greaterThanEqual"></a>

### .greaterThanEqual( a : Node, b : Node ) : OperatorNode

Checks if the first node is greater than or equal to the second.

**a**

The first input.

**b**

The second input.

<a id="hardwareClipping"></a>

### .hardwareClipping() : ClippingNode

TSL function for setting up hardware-based clipping.

<a id="hash"></a>

### .hash( seed : Node.<float> ) : Node.<float>

Generates a hash value in the range `[0, 1]` from the given seed.

**seed**

The seed.

**Returns:** The hash value.

<a id="hashBlur"></a>

### .hashBlur( textureNode : Node.<vec4>, bluramount : Node.<float>, options : Object ) : Node.<vec4>

Applies a hash blur effect to the given texture node.

The approach of this blur is different compared to Gaussian and box blur since it does not rely on a kernel to apply a convolution. Instead, it reads the base texture multiple times in a random pattern and then averages the samples. A typical artifact of this technique is a slightly noisy appearance of the blur which can be mitigated by increasing the number of iterations (see `repeats` parameter). Compared to Gaussian blur, hash blur requires just a single pass.

Reference: [https://www.shadertoy.com/view/4lXXWn](https://www.shadertoy.com/view/4lXXWn).

**textureNode**

The texture node that should be blurred.

**bluramount**

This node determines the amount of blur.

Default is `float(0.1)`.

**options**

Additional options for the hash blur effect.

Default is `{}`.

**repeats**

The number of iterations for the blur effect.

Default is `float(45)`.

**premultipliedAlpha**

Whether to use premultiplied alpha for the blur effect.

Default is `false`.

**Returns:** The blurred texture node.

<a id="hue"></a>

### .hue( color : Node.<vec3>, adjustment : Node.<float> ) : Node.<vec3>

Updates the hue component of the given RGB color while preserving its luminance and saturation.

**color**

The input color.

**adjustment**

Defines the degree of hue rotation in radians. A positive value rotates the hue clockwise, while a negative value rotates it counterclockwise.

Default is `1`.

**Returns:** The updated color.

<a id="increment"></a>

### .increment( a : Node ) : OperatorNode

Increments a node by 1 and returns the previous value.

**a**

The node to increment.

<a id="incrementBefore"></a>

### .incrementBefore( a : Node ) : OperatorNode

Increments a node by 1.

**a**

The node to increment.

<a id="inspect"></a>

### .inspect( node : Node, name : string, callback : function | null ) : Node

Creates an inspector node to wrap around a given node for inspection purposes.

**node**

The node to inspect.

**name**

Optional name for the inspector node.

Default is `''`.

**callback**

Optional callback to modify the node presented by the inspector.

Default is `null`.

**Returns:** The inspected node.

<a id="instance"></a>

### .instance( matrices : InstancedBufferAttribute | StorageInstancedBufferAttribute, colors : InstancedBufferAttribute | StorageInstancedBufferAttribute )

TSL function representing the standard instancing vertex shader setup. Transforms positionLocal and normalLocal, and assigns varying color in-place.

**matrices**

The instanced transformation matrices.

**colors**

The optional instanced colors.

Default is `null`.

<a id="instancedArray"></a>

### .instancedArray( count : number | TypedArray, type : string | Struct ) : StorageBufferNode

TSL function for creating a storage buffer node with a configured `StorageInstancedBufferAttribute`.

**count**

The data count. It is also valid to pass a typed array as an argument.

**type**

The data type.

Default is `'float'`.

<a id="instancedBufferAttribute"></a>

### .instancedBufferAttribute( array : BufferAttribute | InterleavedBuffer | TypedArray, type : string, stride : number, offset : number ) : BufferAttributeNode | Node

TSL function for creating a buffer attribute node but with enabled instancing

**array**

The attribute data.

**type**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**stride**

The buffer stride.

Default is `0`.

**offset**

The buffer offset.

Default is `0`.

<a id="instancedDynamicBufferAttribute"></a>

### .instancedDynamicBufferAttribute( array : BufferAttribute | InterleavedBuffer | TypedArray, type : string, stride : number, offset : number ) : BufferAttributeNode | Node

TSL function for creating a buffer attribute node but with dynamic draw usage and enabled instancing

**array**

The attribute data.

**type**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**stride**

The buffer stride.

Default is `0`.

**offset**

The buffer offset.

Default is `0`.

<a id="instancedMesh"></a>

### .instancedMesh( instancedMesh : InstancedMesh )

TSL wrapper for applying instanced mesh rendering setup.

The instance data of the rendered mesh are bound per object via [ReferenceAttributeNode](ReferenceAttributeNode.md), so instanced meshes share builds.

**instancedMesh**

The instanced mesh.

<a id="intBitsToFloat"></a>

### .intBitsToFloat( value : Node.<int> ) : BitcastNode

Bitcasts an integer or a vector of integers to a corresponding float type with the same element size.

**value**

The integer or vector of integers to bitcast.

<a id="interleavedGradientNoise"></a>

### .interleavedGradientNoise( position : Node.<vec2> ) : Node.<float>

Interleaved Gradient Noise (IGN) from Jimenez 2014.

IGN has "low discrepancy" resulting in evenly distributed samples. It's superior compared to default white noise, blue noise or Bayer.

References:

*   [https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/)
*   [https://blog.demofox.org/2022/01/01/interleaved-gradient-noise-a-different-kind-of-low-discrepancy-sequence/](https://blog.demofox.org/2022/01/01/interleaved-gradient-noise-a-different-kind-of-low-discrepancy-sequence/)

**position**

The input position, usually screen coordinates.

**Returns:** The noise value.

<a id="inverse"></a>

### .inverse( x : Node.<(mat2|mat3|mat4)> ) : Node.<(mat2|mat3|mat4)>

Returns the inverse of a matrix.

**x**

The parameter.

<a id="inverseSqrt"></a>

### .inverseSqrt( x : Node | number ) : Node

Returns the inverse of the square root of the parameter.

**x**

The parameter.

<a id="isBackgroundDepth"></a>

### .isBackgroundDepth( depth : Node.<float> ) : Node.<bool>

Returns `true` if the given depth value belongs to the background, i.e. the cleared far plane. Takes the renderer's reversed depth buffer into account.

**depth**

The depth value.

**Returns:** Whether the depth value belongs to the background.

<a id="isolate"></a>

### .isolate( node : Node ) : IsolateNode

TSL function for creating a cache node.

**node**

The node that should be cached.

<a id="js"></a>

### .js( src : string, includes : Array.<Node> ) : CodeNode

TSL function for creating a JS code node.

**src**

The native code.

**includes**

An array of includes.

<a id="label"></a>

### .label( node : Node, name : string ) : ContextNode

TSL function for defining a label context value for a given node.

**node**

The node whose context should be modified.

**name**

The name/label to set.

**Deprecated:** Yes

<a id="length"></a>

### .length( x : Node ) : Node.<float>

Calculates the length of a vector.

**x**

The parameter.

<a id="lengthSq"></a>

### .lengthSq( a : Node.<(vec2|vec3|vec4)> ) : Node.<float>

Calculate the squared length of a vector.

**a**

The vector.

<a id="lensDirt"></a>

### .lensDirt( textureNode : Node.<vec4>, dirtTextureNode : TextureNode, intensity : Node.<float> ) : Node.<vec4>

Applies a lens dirt effect. The lens dirt texture is revealed wherever the scene's luminance is bright. The input is typically a blurred luminance of the scene, e.g. the result of a bloom pass. A wider blur reveals the dirt over a larger area around bright spots.

**textureNode**

The node that represents the scene's blurred luminance.

**dirtTextureNode**

The lens dirt texture.

**intensity**

Defines the intensity of the lens dirt.

Default is `float(1)`.

**Returns:** The lens dirt.

<a id="lensflare"></a>

### .lensflare( node : TextureNode, params : Object ) : LensflareNode

TSL function for creating a bloom-based lens flare effect.

**node**

The node that represents the scene's bloom.

**params**

The parameter object for configuring the effect.

**ghostTint**

Defines the tint of the flare/ghosts.

Default is `vec3(1, 1, 1)`.

**threshold**

Controls the size and strength of the effect. A higher threshold results in smaller flares.

Default is `float(0.5)`.

**ghostSamples**

Represents the number of flares/ghosts per bright spot which pivot around the center.

Default is `float(4)`.

**ghostSpacing**

Defines the spacing of the flares/ghosts.

Default is `float(0.25)`.

**ghostAttenuationFactor**

Defines the attenuation factor of flares/ghosts.

Default is `float(25)`.

**downSampleRatio**

Defines how downsampling since the effect is usually not rendered at full resolution.

Default is `4`.

<a id="lessThan"></a>

### .lessThan( a : Node, b : Node ) : OperatorNode

Checks if the first node is less than the second.

**a**

The first input.

**b**

The second input.

<a id="lessThanEqual"></a>

### .lessThanEqual( a : Node, b : Node ) : OperatorNode

Checks if the first node is less than or equal to the second.

**a**

The first input.

**b**

The second input.

<a id="lightPosition"></a>

### .lightPosition( light : Light ) : UniformNode.<vec3>

TSL function for getting the position in world space for the given light.

**light**

The light source.

**Returns:** The light's position in world space.

<a id="lightProjectionUV"></a>

### .lightProjectionUV( light : Light, position : Node.<vec3> ) : Node.<vec3>

TSL function for getting projected uv coordinates for the given light. Relevant when using maps with spot lights.

**light**

The light source.

**position**

The position to project.

Default is `positionWorld`.

**Returns:** The projected uvs.

<a id="lightShadowMatrix"></a>

### .lightShadowMatrix( light : Light ) : UniformNode.<mat4>

TSL function for getting a shadow matrix uniform node for the given light.

**light**

The light source.

**Returns:** The shadow matrix uniform node.

<a id="lightTargetDirection"></a>

### .lightTargetDirection( light : Light ) : Node.<vec3>

TSL function for getting the light target direction for the given light.

**light**

The light source.

**Returns:** The light's target direction.

<a id="lightTargetPosition"></a>

### .lightTargetPosition( light : Light ) : UniformNode.<vec3>

TSL function for getting the light target position in world space for the given light.

**light**

The light source.

**Returns:** The light target position in world space.

<a id="lightViewPosition"></a>

### .lightViewPosition( light : Light ) : Node.<vec3>

TSL function for getting the position in view space for the given light.

**light**

The light source.

**Returns:** The light's position in view space.

<a id="lights"></a>

### .lights( lights : Array.<Light> ) : LightsNode

TSL function for creating an instance of `LightsNode` and configuring it with the given array of lights.

**lights**

An array of lights.

**Returns:** The created lights node.

<a id="linearDepth"></a>

### .linearDepth( value : Node.<float> ) : ViewportDepthNode.<float>

TSL function for converting a perspective depth value to linear depth.

**value**

The perspective depth. If `null` is provided, the current fragment's depth is used.

Default is `null`.

<a id="linearToneMapping"></a>

### .linearToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

Linear tone mapping, exposure only.

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="log"></a>

### .log( x : Node | number ) : Node

Returns the natural logarithm of the parameter.

**x**

The parameter.

<a id="log2"></a>

### .log2( x : Node | number ) : Node

Returns the base 2 logarithm of the parameter.

**x**

The parameter.

<a id="logarithmicDepthToViewZ"></a>

### .logarithmicDepthToViewZ( depth : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a logarithmic depth value to a viewZ value.

**depth**

The logarithmic depth.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="luminance"></a>

### .luminance( color : Node.<vec3>, luminanceCoefficients : Node.<vec3> ) : Node.<float>

Computes the luminance for the given RGB color value.

**color**

The color value to compute the luminance for.

**luminanceCoefficients**

The luminance coefficients. By default predefined values of the current working color space are used.

**Returns:** The luminance.

<a id="lut3D"></a>

### .lut3D( node : Node, lut : TextureNode, size : number, intensity : Node.<float> | number ) : Lut3DNode

TSL function for creating a LUT node for color grading via post processing.

**node**

The node that represents the input of the effect.

**lut**

A texture node that represents the lookup table.

**size**

The size of the lookup table.

**intensity**

Controls the intensity of the effect.

<a id="matcapUV"></a>

### .matcapUV() : Node.<vec2>

TSL function for creating a matcap uv node.

Can be used to compute texture coordinates for projecting a matcap onto a mesh. Used by [MeshMatcapNodeMaterial](MeshMatcapNodeMaterial.md).

**Returns:** The matcap UV coordinates.

<a id="materialReference"></a>

### .materialReference( name : string, type : string, material : Material ) : MaterialReferenceNode

TSL function for creating a material reference node.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**material**

The material the property belongs to. When no material is set, the node refers to the material of the current rendered object.

Default is `null`.

<a id="max"></a>

### .max( …values : Node | number ) : Node

Returns the greatest of the given values.

**values**

The values to compare.

<a id="maxMipLevel"></a>

### .maxMipLevel( textureNode : TextureNode ) : MaxMipLevelNode

TSL function for creating a max mip level node.

**textureNode**

The texture node to compute the max mip level for.

<a id="min"></a>

### .min( …values : Node | number ) : Node

Returns the least of the given values.

**values**

The values to compare.

<a id="mix"></a>

### .mix( a : Node | number, b : Node | number, t : Node | number ) : Node

Linearly interpolates between two values.

**a**

The first parameter.

**b**

The second parameter.

**t**

The interpolation value.

<a id="mixElement"></a>

### .mixElement( t : Node | number, e1 : Node | number, e2 : Node | number ) : Node

Alias for `mix()` with a different parameter order.

**t**

The interpolation value.

**e1**

The first parameter.

**e2**

The second parameter.

<a id="mod"></a>

### .mod( a : Node, b : Node ) : OperatorNode

Computes the remainder of dividing the first node by the second one.

**a**

The first input.

**b**

The second input.

<a id="morphColor"></a>

### .morphColor( color : Node.<vec4> ) : Node.<vec4>

TSL function that applies the color morph targets to the given color. The result is computed in the vertex stage.

**color**

The color to morph. Must be available in the vertex stage.

**Returns:** The morphed color.

<a id="morphReference"></a>

### .morphReference( mesh : Mesh )

TSL function representing the vertex shader morph targets blend setup. Dynamically computes morph targets weights and updates positionLocal and normalLocal in-place.

**mesh**

The mesh.

<a id="motionBlur"></a>

### .motionBlur( inputNode : Node.<vec4>, velocity : Node.<vec2>, numSamples : Node.<int> ) : Node.<vec4>

Applies a motion blur effect to the given input node.

**inputNode**

The input node to apply the motion blur for.

**velocity**

The motion vectors of the beauty pass.

**numSamples**

How many samples the effect should use. A higher value results in better quality but is also more expensive.

Default is `int(16)`.

**Returns:** The input node with the motion blur effect applied.

<a id="mrt"></a>

### .mrt( outputNodes : Object.<string, Node> ) : MRTNode

TSL function for creating a MRT node.

**outputNodes**

The MRT outputs.

<a id="mul"></a>

### .mul( a : Node, b : Node, …params : Node ) : OperatorNode

Returns the multiplication of two or more value.

**a**

The first input.

**b**

The second input.

**params**

Additional input parameters.

<a id="negate"></a>

### .negate( x : Node | number ) : Node

Negates the value of the parameter (-x).

**x**

The parameter.

<a id="negateOnBackSide"></a>

### .negateOnBackSide( vector : Node.<vec3> ) : Node.<vec3>

Negates a vector if the rendering occurs on the back side of a face, based on the material's side configuration.

*   If the material's side is `BackSide`, the vector is inverted (negated).
*   If the material's side is `DoubleSide`, the vector is multiplied by `faceDirection` (negated only for back-facing fragments).
*   If the material's side is `FrontSide` (default), the vector remains unchanged.

**vector**

The vector to process.

**Returns:** The processed vector.

<a id="neutralToneMapping"></a>

### .neutralToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

Neutral tone mapping.

Reference: [https://modelviewer.dev/examples/tone-mapping](https://modelviewer.dev/examples/tone-mapping)

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="normalMap"></a>

### .normalMap( node : Node.<vec3>, scaleNode : Node.<vec2> ) : NormalMapNode

TSL function for creating a normal map node.

**node**

Represents the normal map data.

**scaleNode**

Controls the intensity of the effect.

Default is `null`.

<a id="normalize"></a>

### .normalize( x : Node ) : Node

Calculates the unit vector in the same direction as the original vector.

**x**

The input vector.

<a id="not"></a>

### .not( value : Node ) : OperatorNode

Performs logical NOT on a node.

**value**

The value.

<a id="notEqual"></a>

### .notEqual( a : Node, b : Node ) : OperatorNode

Checks if two nodes are not equal.

**a**

The first input.

**b**

The second input.

<a id="objectDirection"></a>

### .objectDirection( object3d : Object3D ) : Object3DNode.<vec3>

TSL function for creating an object 3D node that represents the object's direction in world space.

**object3d**

The 3D object.

<a id="objectPosition"></a>

### .objectPosition( object3d : Object3D ) : Object3DNode.<vec3>

TSL function for creating an object 3D node that represents the object's position in world space.

**object3d**

The 3D object.

<a id="objectRadius"></a>

### .objectRadius( object3d : Object3D ) : Object3DNode.<float>

TSL function for creating an object 3D node that represents the object's radius.

**object3d**

The 3D object.

<a id="objectScale"></a>

### .objectScale( object3d : Object3D ) : Object3DNode.<vec3>

TSL function for creating an object 3D node that represents the object's scale in world space.

**object3d**

The 3D object.

<a id="objectViewPosition"></a>

### .objectViewPosition( object3d : Object3D ) : Object3DNode.<vec3>

TSL function for creating an object 3D node that represents the object's position in view/camera space.

**object3d**

The 3D object.

<a id="objectWorldMatrix"></a>

### .objectWorldMatrix( object3d : Object3D ) : Object3DNode.<mat4>

TSL function for creating an object 3D node that represents the object's world matrix.

**object3d**

The 3D object.

<a id="oitPass"></a>

### .oitPass( scene : Scene, camera : Camera, options : Object ) : OITPassNode

TSL function for creating an OIT pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

**options**

Options for the internal render target.

Default is `{}`.

<a id="oneMinus"></a>

### .oneMinus( x : Node | number ) : Node

Return `1` minus the parameter.

**x**

The parameter.

<a id="or"></a>

### .or( …nodes : Node ) : OperatorNode

Performs a logical OR operation on multiple nodes.

**nodes**

The input nodes to be combined using OR.

<a id="orthographicDepthToViewZ"></a>

### .orthographicDepthToViewZ( depth : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting an orthographic depth value to a viewZ value.

**depth**

The orthographic depth.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="oscSawtooth"></a>

### .oscSawtooth( t : Node.<float> ) : Node.<float>

Generates a sawtooth wave oscillation based on a timer.

**t**

The timer to generate the oscillation with.

**Returns:** The oscillation node.

<a id="oscSine"></a>

### .oscSine( t : Node.<float> ) : Node.<float>

Generates a sine wave oscillation based on a timer.

**t**

The timer to generate the oscillation with.

**Returns:** The oscillation node.

<a id="oscSquare"></a>

### .oscSquare( t : Node.<float> ) : Node.<float>

Generates a square wave oscillation based on a timer.

**t**

The timer to generate the oscillation with.

**Returns:** The oscillation node.

<a id="oscTriangle"></a>

### .oscTriangle( t : Node.<float> ) : Node.<float>

Generates a triangle wave oscillation based on a timer.

**t**

The timer to generate the oscillation with.

**Returns:** The oscillation node.

<a id="outline"></a>

### .outline( scene : Scene, camera : Camera, params : Object ) : OutlineNode

TSL function for creating an outline effect around selected objects.

**scene**

A reference to the scene.

**camera**

The camera the scene is rendered with.

**params**

The configuration parameters.

**selectedObjects**

An array of selected objects.

**edgeThickness**

The thickness of the edges.

Default is `float(1)`.

**edgeGlow**

Can be used for animated glow/pulse effects.

Default is `float(0)`.

**downSampleRatio**

The downsample ratio.

Default is `2`.

<a id="outputStruct"></a>

### .outputStruct( …members : Node ) : OutputStructNode

TSL function for creating an output struct node.

**members**

A parameter list of nodes.

<a id="overloadingFn"></a>

### .overloadingFn( functionNodes : Array.<function()> ) : FunctionOverloadingNode

TSL function for creating a function overloading node.

**functionNodes**

Array of `Fn` function definitions.

<a id="overrideNode"></a>

### .overrideNode( targetNode : Node, callback : function | Node | null, flowNode : Node | null ) : OverrideContextNode

TSL function for creating an `OverrideContextNode` to override a single target node.

```js
material.contextNode = overrideNode( positionLocal, ( builder ) => positionLocal.add( vec3( 1, 0, 0 ) ) );
```

**targetNode**

The target node that should be overridden.

**callback**

A callback function returning the overriding node (which receives the builder as its argument), or the overriding node itself.

Default is `null`.

**flowNode**

The node whose context should be modified.

Default is `null`.

**Returns:** The created override context node.

<a id="overrideNodes"></a>

### .overrideNodes( overrides : Map.<Node, (function()|Node)> | Array.<Array.<(Node|function()|Node)>>, flowNode : Node | null, shaderStage : string ) : OverrideContextNode

TSL function for creating an `OverrideContextNode` to override multiple target nodes.

```js
material.contextNode = overrideNodes( [
	[ positionView, customPositionView ],
	[ positionViewDirection, ( builder ) => customPositionViewDirection ]
] );
```

**overrides**

The overrides mapping target nodes to callback functions or overriding nodes.

**flowNode**

The node whose context should be modified.

Default is `null`.

**shaderStage**

The shader stage the overrides apply to, all stages by default. With fragment overrides, all varyings of the context are evaluated in the fragment stage, e.g. if the surface is reconstructed per fragment.

Default is `null`.

**Returns:** The created override context node.

<a id="pack4xI8"></a>

### .pack4xI8( value : Node.<ivec4> ) : Node.<uint>

Packs the least significant 8 bits of four signed integers into a `uint`.

**value**

The signed integer vector to pack.

**Returns:** The packed value.

<a id="pack4xI8Clamp"></a>

### .pack4xI8Clamp( value : Node.<ivec4> ) : Node.<uint>

Clamps four signed integers to the signed 8-bit range and packs them into a `uint`.

**value**

The signed integer vector to clamp and pack.

**Returns:** The packed value.

<a id="pack4xU8"></a>

### .pack4xU8( value : Node.<uvec4> ) : Node.<uint>

Packs the least significant 8 bits of four unsigned integers into a `uint`.

**value**

The unsigned integer vector to pack.

**Returns:** The packed value.

<a id="pack4xU8Clamp"></a>

### .pack4xU8Clamp( value : Node.<uvec4> ) : Node.<uint>

Clamps four unsigned integers to the unsigned 8-bit range and packs them into a `uint`.

**value**

The unsigned integer vector to clamp and pack.

**Returns:** The packed value.

<a id="packHalf2x16"></a>

### .packHalf2x16( value : Node.<vec2> ) : Node

Converts each component of the vec2 to 16-bit floating-point values. The results are packed into a single unsigned integer.

**value**

The 2-component vector to be packed

<a id="packNormalToRGB"></a>

### .packNormalToRGB( node : Node.<vec3> ) : Node.<vec3>

Packs a normal vector into a color value.

**node**

The direction to pack.

**Returns:** The color.

<a id="packSnorm2x16"></a>

### .packSnorm2x16( value : Node.<vec2> ) : Node

Converts each component of the normalized float to 16-bit integer values. The results are packed into a single unsigned integer. round(clamp(c, -1, +1) \* 32767.0)

**value**

The 2-component vector to be packed

<a id="packSnorm4x8"></a>

### .packSnorm4x8( value : Node.<vec4> ) : Node

Converts each component of the normalized float to 8-bit integer values. The results are packed into a single unsigned integer.

**value**

The 4-component vector to be packed

<a id="packUnorm2x16"></a>

### .packUnorm2x16( value : Node.<vec2> ) : Node

Converts each component of the normalized float to 16-bit integer values. The results are packed into a single unsigned integer. round(clamp(c, 0, +1) \* 65535.0)

**value**

The 2-component vector to be packed

<a id="packUnorm4x8"></a>

### .packUnorm4x8( value : Node.<vec4> ) : Node

Converts each component of the normalized float to 8-bit integer values. The results are packed into a single unsigned integer.

**value**

The 4-component vector to be packed

<a id="parabola"></a>

### .parabola( x : Node.<float>, k : Node.<float> ) : Node.<float>

A function that remaps the `[0,1]` interval into the `[0,1]` interval. The corners are mapped to `0` and the center to `1`. Reference: [https://iquilezles.org/articles/functions/](https://iquilezles.org/articles/functions/).

**x**

The value to remap.

**k**

Allows to control the remapping functions shape by rising the parabola to a power `k`.

**Returns:** The remapped value.

<a id="parallaxBarrierPass"></a>

### .parallaxBarrierPass( scene : Scene, camera : Camera ) : ParallaxBarrierPassNode

TSL function for creating an parallax barrier pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="parallaxUV"></a>

### .parallaxUV( uv : Node.<vec2>, scale : Node.<vec2> ) : Node.<vec2>

TSL function for computing parallax uv coordinates.

**uv**

A uv node.

**scale**

A scale node.

**Returns:** Parallax uv coordinates.

<a id="parameter"></a>

### .parameter( type : string, name : string ) : ParameterNode

TSL function for creating a parameter node.

**type**

The type of the node.

**name**

The name of the parameter in the shader.

<a id="pass"></a>

### .pass( scene : Scene, camera : Camera, options : Object ) : PassNode

TSL function for creating a pass node.

**scene**

A reference to the scene.

**camera**

A reference to the camera.

**options**

Options for the internal render target.

<a id="passTexture"></a>

### .passTexture( pass : PassNode, texture : Texture ) : PassTextureNode

TSL function for creating a pass texture node.

**pass**

The pass node.

**texture**

The output texture.

<a id="pcurve"></a>

### .pcurve( x : Node.<float>, a : Node.<float>, b : Node.<float> ) : Node.<float>

A function that remaps the `[0,1]` interval into the `[0,1]` interval. A generalization of the `parabola()`. Keeps the corners mapped to 0 but allows the control of the shape one either side of the curve. Reference: [https://iquilezles.org/articles/functions/](https://iquilezles.org/articles/functions/).

**x**

The value to remap.

**a**

First control parameter.

**b**

Second control parameter.

**Returns:** The remapped value.

<a id="permute"></a>

### .permute( x : Node.<vec4> ) : Node.<vec4>

Permutation polynomial for noise generation.

**x**

Input vector.

**Returns:** Permuted vector.

<a id="perspectiveDepthToViewZ"></a>

### .perspectiveDepthToViewZ( depth : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a perspective depth value to a viewZ value.

**depth**

The perspective depth.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="pixelationPass"></a>

### .pixelationPass( scene : Scene, camera : Camera, pixelSize : number, normalEdgeStrength : Node.<float> | number, depthEdgeStrength : Node.<float> | number ) : PixelationPassNode

TSL function for creating a pixelation render pass node for post processing.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

**pixelSize**

The pixel size.

Default is `6`.

**normalEdgeStrength**

The normal edge strength.

Default is `0.3`.

**depthEdgeStrength**

The depth edge strength.

Default is `0.4`.

<a id="pmremTexture"></a>

### .pmremTexture( value : Texture, uvNode : Node.<vec3>, levelNode : Node.<float> ) : PMREMNode

TSL function for creating a PMREM node.

**value**

The input texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

<a id="pointShadow"></a>

### .pointShadow( light : PointLight, shadow : PointLightShadow ) : PointShadowNode

TSL function for creating an instance of `PointShadowNode`.

**light**

The shadow casting point light.

**shadow**

An optional point light shadow.

Default is `null`.

**Returns:** The created point shadow node.

<a id="posterize"></a>

### .posterize( sourceNode : Node, stepsNode : Node ) : Node

TSL function for creating a posterize effect which reduces the number of colors in an image, resulting in a more blocky and stylized appearance.

**sourceNode**

The input color.

**stepsNode**

Controls the intensity of the posterization effect. A lower number results in a more blocky appearance.

**Returns:** The posterized color.

<a id="pow"></a>

### .pow( x : Node | number, y : Node | number ) : Node

Return the value of the first parameter raised to the power of the second one.

**x**

The first parameter.

**y**

The second parameter.

<a id="pow2"></a>

### .pow2( x : Node | number ) : Node

Returns the square of the parameter.

**x**

The first parameter.

<a id="pow3"></a>

### .pow3( x : Node | number ) : Node

Returns the cube of the parameter.

**x**

The first parameter.

<a id="pow4"></a>

### .pow4( x : Node | number ) : Node

Returns the fourth power of the parameter.

**x**

The first parameter.

<a id="premultipliedGaussianBlur"></a>

### .premultipliedGaussianBlur( node : Node.<vec4>, directionNode : Node.<(vec2|float)>, sigma : number ) : GaussianBlurNode

TSL function for creating a gaussian blur node for post processing with enabled premultiplied alpha.

**node**

The node that represents the input of the effect.

**directionNode**

Defines the direction and radius of the blur.

**sigma**

Controls the kernel of the blur filter. Higher values mean a wider blur radius.

**Deprecated:** since r180. Use \`gaussianBlur()\` with \`premultipliedAlpha: true\` option instead.

<a id="premultiplyAlpha"></a>

### .premultiplyAlpha( color : Node.<vec4> ) : Node.<vec4>

Premultiplies the RGB channels of a color by its alpha channel.

This function is useful for converting a non-premultiplied alpha color into a premultiplied alpha format, where the RGB values are scaled by the alpha value. Premultiplied alpha is often used in graphics rendering for certain operations, such as compositing and image processing.

**color**

The input color with non-premultiplied alpha.

**Returns:** The color with premultiplied alpha.

<a id="projectionDepth"></a>

### .projectionDepth( depth : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for retrieving the depth value as produced by the camera's projection matrix.

**depth**

The depth value.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="property"></a>

### .property( type : string, name : string, placeholderNode : Node ) : PropertyNode

TSL function for creating a property node.

**type**

The type of the node.

**name**

The name of the property in the shader.

Default is `null`.

**placeholderNode**

The placeholder node if not assigned.

Default is `null`.

<a id="quadBroadcast"></a>

### .quadBroadcast( e : number, id : number ) : number

Broadcasts e from the quad invocation with id equal to id.

**e**

The value to broadcast.

**id**

The quad invocation id to broadcast from.

**Returns:** The broadcast value.

<a id="quadSwapDiagonal"></a>

### .quadSwapDiagonal( e : number ) : number

Swaps e between invocations in the quad diagonally.

**e**

The value to swap from the current invocation.

**Returns:** The value received from the swap operation.

<a id="quadSwapX"></a>

### .quadSwapX( e : number ) : number

Swaps e between invocations in the quad in the X direction.

**e**

The value to swap from the current invocation.

**Returns:** The value received from the swap operation.

<a id="quadSwapY"></a>

### .quadSwapY( e : number ) : number

Swaps e between invocations in the quad in the Y direction.

**e**

The value to swap from the current invocation.

**Returns:** The value received from the swap operation.

<a id="radialBlur"></a>

### .radialBlur( textureNode : Node.<vec4>, options : Object ) : Node.<vec4>

This TSL function blurs an image in a circular pattern, radiating from a configurable center point in screen space.

Radial blurs can be used for different kind of effects like producing simple faked lighting effects also known as "light shafts". The major limitation of this specific usage is the center point can only be defined in 2D so the effect does not honor the depth of 3D objects. Consequently, it is not intended for physically correct lit scenes.

**textureNode**

The texture node that should be blurred.

**options**

Additional options for the radial blur effect.

Default is `{}`.

**center**

The center of the light in screen uvs.

Default is `vec2(0.5, 0.5)`.

**weight**

Base weight factor for each sample in the range `[0,1]`.

Default is `float(0.9)`.

**decay**

Decreases the weight factor so each iteration adds less to the sum. Must be in the range `[0,1]`. If you increase the sample count, you have to increase this option as well to avoid a darking effect.

Default is `float(0.95)`.

**count**

The number if iterations. Should be in the range `[16,64]`.

Default is `int(32)`.

**exposure**

Exposure control of the blur.

Default is `float(5)`.

**Returns:** The blurred texture node.

<a id="radians"></a>

### .radians( x : Node | number ) : Node

Converts a quantity in degrees to radians.

**x**

The input in degrees.

<a id="rand"></a>

### .rand( uv : Node.<vec2> ) : Node.<float>

Returns a random value for the given uv.

**uv**

The uv node.

<a id="range"></a>

### .range( minNode : Node.<any>, maxNode : Node.<any> ) : RangeNode

TSL function for creating a range node.

**minNode**

A node defining the lower bound of the range.

Default is `float()`.

**maxNode**

A node defining the upper bound of the range.

Default is `float()`.

<a id="rangeFogFactor"></a>

### .rangeFogFactor( near : Node, far : Node )

Constructs a new range factor node.

**near**

Defines the near value.

**far**

Defines the far value.

<a id="reciprocal"></a>

### .reciprocal( x : Node | number ) : Node

Returns the reciprocal of the parameter `(1/x)`.

**x**

The parameter.

<a id="reference"></a>

### .reference( name : string, type : string, object : Object ) : ReferenceBaseNode

TSL function for creating a reference base node.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**object**

The object the property belongs to.

### .reference( name : string, type : string, object : Object ) : ReferenceNode

TSL function for creating a reference node.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**object**

The object the property belongs to.

<a id="referenceAttribute"></a>

### .referenceAttribute( name : string, type : string, object : Object ) : ReferenceAttributeNode

TSL function for creating a reference attribute node.

**name**

The name of the property the node refers to.

**type**

The node type. Inferred from the attribute if not set.

Default is `null`.

**object**

The object the property belongs to. The rendered object if not set.

Default is `null`.

<a id="referenceBuffer"></a>

### .referenceBuffer( name : string, type : string, count : number, object : Object ) : ReferenceBaseNode

TSL function for creating a reference base node. Use this function if you want need a reference to an array-like property that should be represented as a uniform buffer.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**count**

The number of value inside the array-like object.

**object**

An array-like object the property belongs to.

### .referenceBuffer( name : string, type : string, count : number, object : Object ) : ReferenceNode

TSL function for creating a reference node. Use this function if you want need a reference to an array-like property that should be represented as a uniform buffer.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**count**

The number of value inside the array-like object.

**object**

An array-like object the property belongs to.

<a id="reflect"></a>

### .reflect( I : Node.<(vec2|vec3|vec4)>, N : Node.<(vec2|vec3|vec4)> ) : Node.<(vec2|vec3|vec4)>

Calculates the reflection direction for an incident vector.

**I**

The incident vector.

**N**

The normal vector.

<a id="reflector"></a>

### .reflector( parameters : Object ) : ReflectorNode

TSL function for creating a reflector node.

**parameters**

An object holding configuration parameters.

Default is `{}`.

**target**

The 3D object the reflector is linked to.

Default is `new Object3D()`.

**resolution**

The resolution scale.

Default is `1`.

**generateMipmaps**

Whether mipmaps should be generated or not.

Default is `false`.

**bounces**

Whether reflectors can render other reflector nodes or not.

Default is `true`.

**depth**

Whether depth data should be generated or not.

Default is `false`.

**samples**

Anti-Aliasing samples of the internal render-target.

**defaultTexture**

The default texture node.

**reflector**

The reflector base node.

<a id="refract"></a>

### .refract( I : Node.<(vec2|vec3|vec4)>, N : Node.<(vec2|vec3|vec4)>, eta : Node.<float> ) : Node.<(vec2|vec3|vec4)>

Calculates the refraction direction for an incident vector.

**I**

The incident vector.

**N**

The normal vector.

**eta**

The ratio of indices of refraction.

<a id="reinhardToneMapping"></a>

### .reinhardToneMapping( color : Node.<vec3>, exposure : Node.<float> ) : Node.<vec3>

Reinhard tone mapping.

Reference: [https://www.cs.utah.edu/docs/techreports/2002/pdf/UUCS-02-001.pdf](https://www.cs.utah.edu/docs/techreports/2002/pdf/UUCS-02-001.pdf)

**color**

The color that should be tone mapped.

**exposure**

The exposure.

**Returns:** The tone mapped color.

<a id="remap"></a>

### .remap( node : Node, inLowNode : Node, inHighNode : Node, outLowNode : Node, outHighNode : Node ) : Node

This node allows to remap a node value from one range into another. E.g a value of `0.4` in the range `[ 0.3, 0.5 ]` should be remapped into the normalized range `[ 0, 1 ]`. `remap` takes care of that and converts the original value of `0.4` to `0.5`.

**node**

The node that should be remapped.

**inLowNode**

The source or current lower bound of the range.

**inHighNode**

The source or current upper bound of the range.

**outLowNode**

The target lower bound of the range.

Default is `float(0)`.

**outHighNode**

The target upper bound of the range.

Default is `float(1)`.

<a id="remapClamp"></a>

### .remapClamp( node : Node, inLowNode : Node, inHighNode : Node, outLowNode : Node, outHighNode : Node ) : Node

This node allows to remap a node value from one range into another but with enabled clamping. E.g a value of `0.4` in the range `[ 0.3, 0.5 ]` should be remapped into the normalized range `[ 0, 1 ]`. `remapClamp` takes care of that and converts the original value of `0.4` to `0.5`.

**node**

The node that should be remapped.

**inLowNode**

The source or current lower bound of the range.

**inHighNode**

The source or current upper bound of the range.

**outLowNode**

The target lower bound of the range.

Default is `float(0)`.

**outHighNode**

The target upper bound of the range.

Default is `float(1)`.

<a id="renderOutput"></a>

### .renderOutput( color : Node, toneMapping : number, outputColorSpace : string ) : RenderOutputNode

TSL function for creating a render output node.

**color**

The color node to process.

**toneMapping**

The tone mapping type.

Default is `null`.

**outputColorSpace**

The output color space.

Default is `null`.

<a id="rendererReference"></a>

### .rendererReference( name : string, type : string, renderer : Renderer ) : RendererReferenceNode

TSL function for creating a renderer reference node.

**name**

The name of the property the node refers to.

**type**

The uniform type that should be used to represent the property value.

**renderer**

The renderer the property belongs to. When no renderer is set, the node refers to the renderer of the current state.

Default is `null`.

<a id="replaceDefaultUV"></a>

### .replaceDefaultUV( callback : function, node : Node ) : ContextNode

Replaces the default UV coordinates used in texture lookups.

```js
material.contextNode = replaceDefaultUV( ( textureNode ) => {
	// ...
	return customUVCoordinates;
} );
```

**callback**

A callback that receives the texture node and must return the new uv coordinates.

**node**

An optional node to which the context will be applied.

Default is `null`.

**Returns:** A context node that replaces the default UV coordinates.

<a id="retroPass"></a>

### .retroPass( scene : Scene, camera : Camera, options : Object ) : RetroPassNode

Creates a new RetroPassNode instance for PS1-style rendering.

The retro pass applies vertex snapping, affine texture mapping, and low-resolution rendering to achieve an authentic PlayStation 1 aesthetic. Combine with other post-processing effects like dithering, posterization, and scanlines for full retro look.

```js
// Combined with other effects
let pipeline = retroPass( scene, camera );
pipeline = bayerDither( pipeline, 32 );
pipeline = posterize( pipeline, 32 );
renderPipeline.outputNode = pipeline;
```

**scene**

The scene to render.

**camera**

The camera to render from.

**options**

Additional options for the retro pass.

Default is `{}`.

**affineDistortion**

An optional node to apply affine distortion to UVs.

Default is `null`.

**Returns:** A new RetroPassNode instance.

<a id="rgbShift"></a>

### .rgbShift( node : Node.<vec4>, amount : number | Node.<float>, angle : number | Node.<float> ) : RGBShiftNode

TSL function for creating a RGB shift or split effect for post processing.

**node**

The node that represents the input of the effect.

**amount**

The amount of the RGB shift.

Default is `0.005`.

**angle**

Defines in which direction colors are shifted.

Default is `0`.

<a id="rotate"></a>

### .rotate( positionNode : Node, rotationNode : Node, order : string ) : RotateNode

TSL function for creating a rotate node.

**positionNode**

The position node.

**rotationNode**

Represents the rotation that is applied to the position node. Depending on whether the position data are 2D or 3D, the rotation is expressed a single float value or an Euler value.

**order**

The Euler rotation order. Only used for 3D rotation.

Default is `'XYZ'`.

<a id="rotateUV"></a>

### .rotateUV( uv : Node.<vec2>, rotation : Node.<float>, center : Node.<vec2> ) : Node.<vec2>

Rotates the given uv coordinates around a center point

**uv**

The uv coordinates.

**rotation**

The rotation defined in radians.

**center**

The center of rotation

**Returns:** The rotated uv coordinates.

<a id="roughnessToMip"></a>

### .roughnessToMip( roughness : Node.<float>, maxLod : Node.<float> ) : Node.<float>

Returns the mip level of a PMREM that has been prefiltered for the given roughness. Uses the inverse of `PMREMGenerator.lodToRoughness()`.

**roughness**

The roughness.

**maxLod**

The last mip level of the PMREM.

See:

*   [Filament: perceptualRoughnessToLod()](https://github.com/google/filament/blob/main/shaders/src/surface_light_indirect.fs)

**Returns:** The mip level.

<a id="round"></a>

### .round( x : Node | number ) : Node

Rounds the parameter to the nearest integer.

**x**

The parameter.

<a id="rtt"></a>

### .rtt( node : Node, width : number, height : number, options : Object ) : RTTNode

TSL function for creating a RTT node.

**node**

The node to render a texture with.

**width**

The width of the internal render target. If no width is applied, the render target is automatically resized.

Default is `null`.

**height**

The height of the internal render target.

Default is `null`.

**options**

The options for the internal render target.

Default is `{}`.

**type**

The texture type.

Default is `HalfFloatType`.

**autoUpdate**

Whether the texture should automatically be updated or not.

Default is `true`.

**resolutionScale**

The resolution scale.

Default is `1`.

<a id="sRGBTransferEOTF"></a>

### .sRGBTransferEOTF( color : Node.<vec3> ) : Node.<vec3>

Converts the given color value from sRGB to linear-sRGB color space.

**color**

The sRGB color.

**Returns:** The linear-sRGB color.

<a id="sRGBTransferOETF"></a>

### .sRGBTransferOETF( color : Node.<vec3> ) : Node.<vec3>

Converts the given color value from linear-sRGB to sRGB color space.

**color**

The linear-sRGB color.

**Returns:** The sRGB color.

<a id="sampler"></a>

### .sampler( value : TextureNode | Texture ) : Node

Converts a texture or texture node to a sampler.

**value**

The texture or texture node to convert.

<a id="samplerComparison"></a>

### .samplerComparison( value : TextureNode | Texture ) : Node

Converts a texture or texture node to a sampler comparison.

**value**

The texture or texture node to convert.

<a id="saturate"></a>

### .saturate( value : Node | number ) : Node

Constrains a value between `0` and `1`.

**value**

The value to constrain.

<a id="saturation"></a>

### .saturation( color : Node.<vec3>, adjustment : Node.<float>, luminanceCoefficients : Node.<vec3> ) : Node.<vec3>

Super-saturates or desaturates the given RGB color.

**color**

The input color.

**adjustment**

Specifies the amount of the conversion. A value under `1` desaturates the color, a value over `1` super-saturates it.

Default is `1`.

**luminanceCoefficients**

The luminance coefficients. By default predefined values of the current working color space are used.

**Returns:** The saturated color.

<a id="scanlines"></a>

### .scanlines( color : Node.<vec3>, intensity : Node.<float>, count : Node.<float>, speed : Node.<float>, coord : Node.<vec2> ) : Node.<vec3>

Applies scanline effect to simulate CRT monitor horizontal lines with animation.

**color**

The input color.

**intensity**

The intensity of the scanlines (0-1).

Default is `0.3`.

**count**

The number of scanlines (typically matches vertical resolution).

Default is `240`.

**speed**

The scroll speed of scanlines (0 = static, 1 = normal CRT roll).

Default is `0.0`.

**coord**

The UV coordinates to use for scanlines.

Default is `uv()`.

**Returns:** The color with scanlines applied.

<a id="select"></a>

### .select( condNode : Node, ifNode : Node, elseNode : Node ) : ConditionalNode

TSL function for creating a conditional node.

**condNode**

The node that defines the condition.

**ifNode**

The node that is evaluate when the condition ends up `true`.

**elseNode**

The node that is evaluate when the condition ends up `false`.

Default is `null`.

<a id="sepia"></a>

### .sepia( color : Node.<vec4> ) : Node.<vec4>

Applies a sepia effect to the given color node.

**color**

The color node to apply the sepia for.

**Returns:** The updated color node.

<a id="setName"></a>

### .setName( node : Node, name : string ) : ContextNode

TSL function for defining a name for the context value for a given node.

**node**

The node whose context should be modified.

**name**

The name to set.

<a id="shadow"></a>

### .shadow( light : Light, shadow : LightShadow ) : ShadowNode

TSL function for creating an instance of `ShadowNode`.

**light**

The shadow casting light.

**shadow**

The light shadow.

**Returns:** The created shadow node.

<a id="shapeCircle"></a>

### .shapeCircle( coord : Node.<vec2> ) : Node.<float>

Generates a circle based on the uv coordinates.

**coord**

The uv to generate the circle.

**Returns:** The circle shape.

<a id="sharedUniformGroup"></a>

### .sharedUniformGroup( name : string, order : number ) : UniformGroupNode

TSL function for creating a shared uniform group node with the given name and order.

**name**

The name of the uniform group node.

**order**

Influences the internal sorting.

Default is `0`.

<a id="sharpen"></a>

### .sharpen( node : Node.<vec4>, sharpness : number | Node.<float>, denoise : boolean | Node.<bool> ) : SharpenNode

TSL function for creating a sharpen node for post processing.

**node**

The node that represents the input of the effect.

**sharpness**

Sharpening strength. 0 = maximum, 2 = none.

Default is `0.2`.

**denoise**

Whether to attenuate sharpening in noisy areas.

Default is `false`.

<a id="shiftLeft"></a>

### .shiftLeft( a : Node, b : Node ) : OperatorNode

Shifts a node to the left.

**a**

The node to shift.

**b**

The value to shift.

<a id="shiftRight"></a>

### .shiftRight( a : Node, b : Node ) : OperatorNode

Shifts a node to the right.

**a**

The node to shift.

**b**

The value to shift.

<a id="sign"></a>

### .sign( x : Node | number ) : Node

Extracts the sign of the parameter.

**x**

The parameter.

<a id="sin"></a>

### .sin( x : Node | number ) : Node

Returns the sine of the parameter.

**x**

The parameter.

<a id="sinc"></a>

### .sinc( x : Node.<float>, k : Node.<float> ) : Node.<float>

A phase shifted sinus curve that starts at zero and ends at zero, with bouncing behavior. Reference: [https://iquilezles.org/articles/functions/](https://iquilezles.org/articles/functions/).

**x**

The value to compute the sin for.

**k**

Controls the amount of bounces.

**Returns:** The result value.

<a id="sinh"></a>

### .sinh( x : Node | number ) : Node

Returns the hyperbolic sine of the parameter.

**x**

The parameter.

<a id="skinning"></a>

### .skinning( skinnedMesh : SkinnedMesh )

TSL function representing the standard skeletal animation vertex shader setup. Transforms positionLocal, normalLocal, and tangentLocal in-place.

**skinnedMesh**

The skinned mesh.

<a id="smaa"></a>

### .smaa( node : Node.<vec4> ) : SMAANode

TSL function for creating a SMAA node for anti-aliasing via post processing.

**node**

The node that represents the input of the effect.

<a id="smoothstep"></a>

### .smoothstep( low : Node | number, high : Node | number, x : Node | number ) : Node

Performs a Hermite interpolation between two values.

**low**

The value of the lower edge of the Hermite function.

**high**

The value of the upper edge of the Hermite function.

**x**

The source value for interpolation.

<a id="smoothstepElement"></a>

### .smoothstepElement( x : Node | number, low : Node | number, high : Node | number ) : Node

Alias for `smoothstep()` with a different parameter order.

**x**

The source value for interpolation.

**low**

The value of the lower edge of the Hermite function.

**high**

The value of the upper edge of the Hermite function.

<a id="snoise"></a>

### .snoise( v : Node.<vec3> ) : Node.<float>

3D Simplex noise implementation in TSL.

**v**

Input coordinate vector.

**Returns:** Simplex noise value.

<a id="snoiseVec3"></a>

### .snoiseVec3( x : Node.<vec3> ) : Node.<vec3>

3D Simplex noise vector. Returns a vec3 containing three independent noise samples.

**x**

Input coordinate vector.

**Returns:** Vector of three noise values.

<a id="sobel"></a>

### .sobel( node : Node.<vec4> ) : SobelOperatorNode

TSL function for creating a sobel operator node which performs edge detection with a sobel filter.

**node**

The node that represents the input of the effect.

<a id="spherizeUV"></a>

### .spherizeUV( uv : Node.<vec2>, strength : Node.<float>, center : Node.<vec2> ) : Node.<vec2>

Applies a spherical warping effect to the given uv coordinates.

**uv**

The uv coordinates.

**strength**

The strength of the effect.

**center**

The center point

**Returns:** The updated uv coordinates.

<a id="spritesheetUV"></a>

### .spritesheetUV( countNode : Node.<vec2>, uvNode : Node.<vec2>, frameNode : Node.<float> ) : Node.<vec2>

TSL function for computing texture coordinates for animated sprite sheets.

```js
const uvNode = spritesheetUV( vec2( 6, 6 ), uv(), time.mul( animationSpeed ) );
material.colorNode = texture( spriteSheet, uvNode );
```

**countNode**

The node that defines the number of sprites in the x and y direction (e.g 6x6).

**uvNode**

The uv node.

Default is `uv()`.

**frameNode**

The node that defines the current frame/sprite.

Default is `float(0)`.

<a id="sqrt"></a>

### .sqrt( x : Node | number ) : Node

Returns the square root of the parameter.

**x**

The parameter.

<a id="ssaaPass"></a>

### .ssaaPass( scene : Scene, camera : Camera ) : SSAAPassNode

TSL function for creating a SSAA pass node for Supersampling Anti-Aliasing.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="ssao"></a>

### .ssao( depthNode : Node.<float>, normalNode : Node.<vec3>, camera : Camera ) : SSAONode

TSL function for creating a fast screen-space ambient occlusion (SSAO) effect.

**depthNode**

A node that represents the scene's depth.

**normalNode**

A node that represents the scene's normals.

**camera**

The camera the scene is rendered with.

<a id="ssgi"></a>

### .ssgi( beautyNode : TextureNode, depthNode : TextureNode, normalNode : TextureNode, camera : Camera ) : SSGINode

TSL function for creating a SSGI effect.

**beautyNode**

The texture node that represents the input of the effect.

**depthNode**

A texture node that represents the scene's depth.

**normalNode**

A texture node that represents the scene's normals.

**camera**

The camera the scene is rendered with.

<a id="ssr"></a>

### .ssr( colorNode : Node.<vec4>, depthNode : Node.<float>, normalNode : Node.<vec3>, options : SSRNodeOptions ) : SSRNode

TSL function for creating screen space reflections (SSR).

**colorNode**

The node that represents the beauty pass.

**depthNode**

A node that represents the beauty pass's depth.

**normalNode**

A node that represents the beauty pass's normals.

**options**

Optional inputs for material and environment data.

<a id="sss"></a>

### .sss( depthNode : TextureNode, camera : Camera, mainLight : DirectionalLight ) : SSSNode

TSL function for creating a SSS effect.

**depthNode**

A texture node that represents the scene's depth.

**camera**

The camera the scene is rendered with.

**mainLight**

The main directional light of the scene.

<a id="stack"></a>

### .stack( parent : StackNode ) : StackNode

TSL function for creating a stack node.

**parent**

The parent stack node.

Default is `null`.

<a id="step"></a>

### .step( x : Node | number, y : Node | number ) : Node

Generate a step function by comparing two values.

**x**

The y parameter.

**y**

The x parameter.

<a id="stepElement"></a>

### .stepElement( x : Node | number, edge : Node | number ) : Node

Alias for `step()` with a different parameter order.

**x**

The source value for interpolation.

**edge**

The edge value.

<a id="stereoPass"></a>

### .stereoPass( scene : Scene, camera : Camera ) : StereoPassNode

TSL function for creating a stereo pass node for stereoscopic rendering.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="storage"></a>

### .storage( value : StorageBufferAttribute | StorageInstancedBufferAttribute | BufferAttribute, type : string | Struct, count : number ) : StorageBufferNode

TSL function for creating a storage buffer node.

**value**

The buffer data.

**type**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**count**

The buffer count.

Default is `0`.

<a id="storageBarrier"></a>

### .storageBarrier() : BarrierNode

TSL function for creating a storage barrier. All invocations must wait for each access to variables within the 'storage' address space to complete before the barrier can be passed.

<a id="storageElement"></a>

### .storageElement( storageBufferNode : StorageBufferNode, indexNode : Node ) : StorageArrayElementNode

TSL function for creating a storage element node.

**storageBufferNode**

The storage buffer node.

**indexNode**

The index node that defines the element access.

<a id="storageTexture"></a>

### .storageTexture( value : StorageTexture, uvNode : Node.<(vec2|vec3)>, storeNode : Node ) : StorageTextureNode

TSL function for creating a storage texture node.

**value**

The storage texture.

**uvNode**

The uv node.

**storeNode**

The value node that should be stored in the texture.

Default is `null`.

<a id="storageTexture3D"></a>

### .storageTexture3D( value : Storage3DTexture, uvNode : Node.<vec3>, storeNode : Node ) : StorageTexture3DNode

TSL function for creating a 3D storage texture node.

**value**

The 3D storage texture.

**uvNode**

The uv node.

Default is `null`.

**storeNode**

The value node that should be stored in the texture.

Default is `null`.

<a id="struct"></a>

### .struct( membersLayout : Object, name : string ) : function

TSL function for creating a struct node.

**membersLayout**

The layout of the struct members.

**name**

The name of the struct.

Default is `null`.

**Returns:** The struct function.

<a id="sub"></a>

### .sub( a : Node, b : Node, …params : Node ) : OperatorNode

Returns the subtraction of two or more value.

**a**

The first input.

**b**

The second input.

**params**

Additional input parameters.

<a id="subBuild"></a>

### .subBuild( node : Node, name : string, type : string ) : Node

Creates a new sub-build node.

**node**

The node to be built in the sub-build.

**name**

The name of the sub-build.

**type**

The type of the node, if known.

Default is `null`.

**Returns:** A node object wrapping the SubBuildNode instance.

<a id="subgroupAdd"></a>

### .subgroupAdd( e : number ) : number

A reduction that adds e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The accumulated result of the reduction operation.

<a id="subgroupAll"></a>

### .subgroupAll( e : boolean ) : bool

Returns true if e is true for all active invocations in the subgroup.

**e**

The predicate provided by the current invocation.

**Returns:** The result of the computation.

<a id="subgroupAnd"></a>

### .subgroupAnd( e : number ) : number

A reduction that performs a bitwise and of e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The result of the reduction operation.

<a id="subgroupAny"></a>

### .subgroupAny( e : boolean ) : bool

Returns true if e is true for any active invocation in the subgroup

**e**

The predicate provided by the current invocation.

**Returns:** The result of the computation.

<a id="subgroupBallot"></a>

### .subgroupBallot( pred : bool ) : vec4..<u32>

Returns a set of bitfields where the bit corresponding to subgroup\_invocation\_id is 1 if pred is true for that active invocation and 0 otherwise.

**pred**

A boolean that sets the bit corresponding to the invocations subgroup invocation id.

**Returns:**

*   A bitfield corresponding to the pred value of each subgroup invocation.

<a id="subgroupBroadcast"></a>

### .subgroupBroadcast( e : number, id : number ) : number

Broadcasts e from the invocation whose subgroup\_invocation\_id matches id, to all active invocations.

**e**

The value to broadcast from subgroup invocation 'id'.

**id**

The subgroup invocation to broadcast from.

**Returns:** The broadcast value.

<a id="subgroupBroadcastFirst"></a>

### .subgroupBroadcastFirst( e : number ) : number

Broadcasts e from the active invocation with the lowest subgroup\_invocation\_id in the subgroup to all other active invocations.

**e**

The value to broadcast from the lowest subgroup invocation.

**Returns:** The broadcast value.

<a id="subgroupElect"></a>

### .subgroupElect() : bool

Returns true if this invocation has the lowest subgroup\_invocation\_id among active invocations in the subgroup.

**Returns:** The result of the computation.

<a id="subgroupExclusiveAdd"></a>

### .subgroupExclusiveAdd( e : number ) : number

An exclusive scan that returns the sum of e for all active invocations with subgroup\_invocation\_id less than this invocation.

**e**

The value provided to the exclusive scan by the current invocation.

**Returns:** The accumulated result of the exclusive scan operation.

<a id="subgroupExclusiveMul"></a>

### .subgroupExclusiveMul( e : number ) : number

An exclusive scan that returns the product of e for all active invocations with subgroup\_invocation\_id less than this invocation.

**e**

The value provided to the exclusive scan by the current invocation.

**Returns:** The accumulated result of the exclusive scan operation.

<a id="subgroupInclusiveAdd"></a>

### .subgroupInclusiveAdd( e : number ) : number

An inclusive scan returning the sum of e for all active invocations with subgroup\_invocation\_id less than or equal to this invocation.

**e**

The value provided to the inclusive scan by the current invocation.

**Returns:** The accumulated result of the inclusive scan operation.

<a id="subgroupInclusiveMul"></a>

### .subgroupInclusiveMul( e : number ) : number

An inclusive scan returning the product of e for all active invocations with subgroup\_invocation\_id less than or equal to this invocation.

**e**

The value provided to the inclusive scan by the current invocation.

**Returns:** The accumulated result of the inclusive scan operation.

<a id="subgroupMax"></a>

### .subgroupMax( e : number ) : number

A reduction that performs a max of e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The result of the reduction operation.

<a id="subgroupMin"></a>

### .subgroupMin( e : number ) : number

A reduction that performs a min of e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The result of the reduction operation.

<a id="subgroupMul"></a>

### .subgroupMul( e : number ) : number

A reduction that multiplies e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The accumulated result of the reduction operation.

<a id="subgroupOr"></a>

### .subgroupOr( e : number ) : number

A reduction that performs a bitwise or of e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The result of the reduction operation.

<a id="subgroupShuffle"></a>

### .subgroupShuffle( v : number, id : number ) : number

Returns v from the active invocation whose subgroup\_invocation\_id matches id

**v**

The value to return from subgroup invocation id^mask.

**id**

The subgroup invocation which returns the value v.

**Returns:** The broadcast value.

<a id="subgroupShuffleDown"></a>

### .subgroupShuffleDown( v : number, delta : number ) : number

Returns v from the active invocation whose subgroup\_invocation\_id matches subgroup\_invocation\_id + delta

**v**

The value to return from subgroup invocation id^mask.

**delta**

A value that offsets the current subgroup invocation.

**Returns:** The broadcast value.

<a id="subgroupShuffleUp"></a>

### .subgroupShuffleUp( v : number, delta : number ) : number

Returns v from the active invocation whose subgroup\_invocation\_id matches subgroup\_invocation\_id - delta

**v**

The value to return from subgroup invocation id^mask.

**delta**

A value that offsets the current in.

**Returns:** The broadcast value.

<a id="subgroupShuffleXor"></a>

### .subgroupShuffleXor( v : number, mask : number ) : number

Returns v from the active invocation whose subgroup\_invocation\_id matches subgroup\_invocation\_id ^ mask.

**v**

The value to return from subgroup invocation id^mask.

**mask**

A bitmask that determines the target invocation via a XOR operation.

**Returns:** The broadcast value.

<a id="subgroupXor"></a>

### .subgroupXor( e : number ) : number

A reduction that performs a bitwise xor of e among all active invocations and returns that result.

**e**

The value provided to the reduction by the current invocation.

**Returns:** The result of the reduction operation.

<a id="sunShadow"></a>

### .sunShadow( light : SunLight, shadow : SunLightShadow ) : SunShadowNode

TSL function for creating an instance of `SunShadowNode`.

**light**

The shadow casting sun light.

**shadow**

An optional sun light shadow.

Default is `null`.

**Returns:** The created sun shadow node.

<a id="taau"></a>

### .taau( beautyNode : TextureNode, depthNode : TextureNode, velocityNode : TextureNode, camera : Camera ) : TAAUNode

TSL function for creating a TAAU node for Temporal Anti-Aliasing Upscaling.

**beautyNode**

The texture node that represents the input of the effect.

**depthNode**

A node that represents the scene's depth.

**velocityNode**

A node that represents the scene's velocity.

**camera**

The camera the scene is rendered with.

<a id="tan"></a>

### .tan( x : Node | number ) : Node

Returns the tangent of the parameter.

**x**

The parameter.

<a id="tanh"></a>

### .tanh( x : Node | number ) : Node

Returns the hyperbolic tangent of the parameter.

**x**

The parameter.

<a id="texture"></a>

### .texture( value : Texture | TextureNode, uvNode : Node.<(vec2|vec3)>, levelNode : Node.<int>, biasNode : Node.<float> ) : TextureNode

TSL function for creating a texture node or sample a texture node already existing.

**value**

The texture.

Default is `EmptyTexture`.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="texture3D"></a>

### .texture3D( value : Data3DTexture, uvNode : Node.<vec3>, levelNode : Node.<int> ) : Texture3DNode

TSL function for creating a 3D texture node.

**value**

The 3D texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

<a id="texture3DLevel"></a>

### .texture3DLevel( value : Texture | TextureNode, uvNode : Node.<vec3>, levelNode : Node.<int> ) : TextureNode

TSL function for creating a texture node that fetches/loads texels without interpolation.

**value**

The texture.

Default is `EmptyTexture`.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

<a id="texture3DLoad"></a>

### .texture3DLoad( value : Texture | TextureNode, uvNode : Node.<vec3>, levelNode : Node.<int>, biasNode : Node.<float> ) : TextureNode

TSL function for creating a texture node that fetches/loads texels without interpolation.

**value**

The texture.

Default is `EmptyTexture`.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="textureBarrier"></a>

### .textureBarrier() : BarrierNode

TSL function for creating a texture barrier. All invocations must wait for each access to variables within the 'texture' address space to complete before the barrier can be passed.

<a id="textureBase"></a>

### .textureBase( value : Texture, uvNode : Node.<(vec2|vec3)>, levelNode : Node.<int>, biasNode : Node.<float> ) : TextureNode

TSL function for creating a texture node.

**value**

The texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="textureBicubic"></a>

### .textureBicubic( textureNode : TextureNode, strength : Node.<float> ) : Node

Applies mipped bicubic texture filtering to the given texture node.

**textureNode**

The texture node that should be filtered.

**strength**

Defines the strength of the bicubic filtering.

**Returns:** The filtered texture sample.

<a id="textureBicubicLevel"></a>

### .textureBicubicLevel( textureNode : TextureNode, lodNode : Node.<float> ) : Node

Applies mipped bicubic texture filtering to the given texture node.

**textureNode**

The texture node that should be filtered.

**lodNode**

Defines the LOD to sample from.

**Returns:** The filtered texture sample.

<a id="textureLoad"></a>

### .textureLoad( value : Texture | TextureNode, uvNode : Node.<(vec2|vec3)>, levelNode : Node.<int>, biasNode : Node.<float> ) : TextureNode

TSL function for creating a texture node that fetches/loads texels without interpolation.

**value**

The texture.

Default is `EmptyTexture`.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

**biasNode**

The bias node.

Default is `null`.

<a id="textureSize"></a>

### .textureSize( textureNode : TextureNode, levelNode : Node.<int> ) : TextureSizeNode

TSL function for creating a texture size node.

**textureNode**

A texture node which size should be retrieved.

**levelNode**

A level node which defines the requested mip.

Default is `null`.

<a id="textureStore"></a>

### .textureStore( value : StorageTexture | StorageTextureNode, uvNode : Node.<(vec2|vec3)>, storeNode : Node ) : StorageTextureNode

TSL function for storing a value in a storage texture.

Unlike [storageTexture](#storageTexture), this function also accepts an existing storage texture node and is intended for performing the store operation itself.

**value**

The storage texture or storage texture node.

**uvNode**

The uv node.

**storeNode**

The value node that should be stored in the texture.

Default is `null`.

<a id="toneMapping"></a>

### .toneMapping( mapping : number, exposure : Node.<float> | number, color : Node.<vec3> | Color ) : ToneMappingNode.<vec3>

TSL function for creating a tone mapping node.

**mapping**

The tone mapping type.

**exposure**

The tone mapping exposure.

**color**

The color node to process.

<a id="toonOutlinePass"></a>

### .toonOutlinePass( scene : Scene, camera : Camera, color : Color, thickness : number, alpha : number ) : ToonOutlinePassNode

TSL function for creating a toon outline pass node.

**scene**

A reference to the scene.

**camera**

A reference to the camera.

**color**

Defines the outline's color.

**thickness**

Defines the outline's thickness.

Default is `0.003`.

**alpha**

Defines the outline's alpha.

Default is `1`.

<a id="traa"></a>

### .traa( beautyNode : TextureNode, depthNode : TextureNode, velocityNode : TextureNode, camera : Camera ) : TRAANode

TSL function for creating a TRAA node for Temporal Reprojection Anti-Aliasing.

**beautyNode**

The texture node that represents the input of the effect.

**depthNode**

A node that represents the scene's depth.

**velocityNode**

A node that represents the scene's velocity.

**camera**

The camera the scene is rendered with.

<a id="transformDirection"></a>

### .transformDirection( direction : Node.<(vec2|vec3|vec4)>, matrix : Node.<(mat2|mat3|mat4)> ) : Node

Transforms the direction of a vector by a matrix and then normalizes the result.

**direction**

The direction vector.

**matrix**

The transformation matrix.

<a id="transformNormal"></a>

### .transformNormal( normal : Node.<vec3>, matrix : Node.<(mat3|mat4)> ) : Node.<vec3>

Transforms the normal by the normal matrix of the given matrix and then normalizes the result.

**normal**

The normal.

**matrix**

The matrix.

Default is `modelWorldMatrix`.

**Returns:** The transformed normal.

<a id="transformNormalByInverseViewMatrix"></a>

### .transformNormalByInverseViewMatrix( normal : Node.<vec3>, viewMatrix : Node.<(mat3|mat4)> ) : Node.<vec3>

Transforms a normal vector by the inverse of the view matrix and then normalizes the result.

The upper-left 3x3 of the view matrix is assumed to be orthonormal, so post-multiplying by the view matrix is equivalent to pre-multiplying by its inverse.

**normal**

The normal vector, given in view space.

**viewMatrix**

The view matrix.

**Returns:** The normal vector in world space.

<a id="transformNormalByViewMatrix"></a>

### .transformNormalByViewMatrix( normal : Node.<vec3>, viewMatrix : Node.<(mat3|mat4)> ) : Node.<vec3>

Transforms a normal vector by the view matrix and then normalizes the result.

The upper-left 3x3 of the view matrix is assumed to be orthonormal, so the normal can be transformed directly without involving the normal matrix.

**normal**

The normal vector, given in world space.

**viewMatrix**

The view matrix.

**Returns:** The normal vector in view space.

<a id="transformNormalToView"></a>

### .transformNormalToView( normal : Node.<vec3>, builder : NodeBuilder ) : Node.<vec3>

Transforms the given normal from local to view space.

**normal**

The normal.

**builder**

The current node builder.

**Returns:** The transformed normal.

<a id="transition"></a>

### .transition( nodeA : Node.<vec4>, nodeB : Node.<vec4>, mixTextureNode : Node.<vec4>, mixRatio : Node.<float> | number, threshold : Node.<float> | number, useTexture : Node.<float> | number ) : TransitionNode

TSL function for creating a transition node for post processing.

**nodeA**

A texture node that represents the beauty pass of the first scene.

**nodeB**

A texture node that represents the beauty pass of the second scene.

**mixTextureNode**

A texture that defines how the transition effect should look like.

**mixRatio**

The interpolation factor that controls the mix.

**threshold**

Can be used to tweak the linear interpolation.

**useTexture**

Whether `mixTextureNode` should influence the transition or not.

<a id="transpose"></a>

### .transpose( x : Node.<(mat2|mat3|mat4)> ) : Node

Returns the transpose of a matrix.

**x**

The parameter.

<a id="triNoise3D"></a>

### .triNoise3D( position : Node.<vec3>, speed : Node.<float>, time : Node.<float> ) : Node.<float>

Generates a noise value from the given position, speed and time parameters.

**position**

The position.

**speed**

The speed.

**time**

The time.

**Returns:** The generated noise.

<a id="triplanarTexture"></a>

### .triplanarTexture( textureXNode : Node, textureYNode : Node, textureZNode : Node, scaleNode : Node.<float>, positionNode : Node.<vec3>, normalNode : Node.<vec3> ) : Node.<vec4>

TSL function for creating a triplanar textures node.

**textureXNode**

First texture node.

**textureYNode**

Second texture node. When not set, the shader will sample from `textureXNode` instead.

Default is `null`.

**textureZNode**

Third texture node. When not set, the shader will sample from `textureXNode` instead.

Default is `null`.

**scaleNode**

The scale node.

Default is `float(1)`.

**positionNode**

Vertex positions in local space.

Default is `positionLocal`.

**normalNode**

Normals in local space.

Default is `normalLocal`.

<a id="triplanarTextures"></a>

### .triplanarTextures( textureXNode : Node, textureYNode : Node, textureZNode : Node, scaleNode : Node.<float>, positionNode : Node.<vec3>, normalNode : Node.<vec3> ) : Node.<vec4>

TSL function for creating a triplanar textures node.

Can be used for triplanar texture mapping.

```js
material.colorNode = triplanarTexture( texture( diffuseMap ) );
```

**textureXNode**

First texture node.

**textureYNode**

Second texture node. When not set, the shader will sample from `textureXNode` instead.

Default is `null`.

**textureZNode**

Third texture node. When not set, the shader will sample from `textureXNode` instead.

Default is `null`.

**scaleNode**

The scale node.

Default is `float(1)`.

**positionNode**

Vertex positions in local space.

Default is `positionLocal`.

**normalNode**

Normals in local space.

Default is `normalLocal`.

<a id="trunc"></a>

### .trunc( x : Node | number ) : Node

Truncates the parameter, removing the fractional part.

**x**

The parameter.

<a id="uintBitsToFloat"></a>

### .uintBitsToFloat( value : Node.<uint> ) : BitcastNode

Bitcast an unsigned integer or a vector of unsigned integers to a corresponding float type with the same element size.

**value**

The unsigned integer or vector of unsigned integers to bitcast.

<a id="uniform"></a>

### .uniform( value : any | string, type : string ) : UniformNode

TSL function for creating a uniform node.

**value**

The value of this uniform or your type. Usually a JS primitive or three.js object (vector, matrix, color, texture).

**type**

The node type. If no explicit type is defined, the node tries to derive the type from its value.

<a id="uniformArray"></a>

### .uniformArray( values : Array.<any>, nodeType : string ) : UniformArrayNode

TSL function for creating an uniform array node.

**values**

Array-like data.

**nodeType**

The data type of the array elements.

<a id="uniformCubeTexture"></a>

### .uniformCubeTexture( value : CubeTexture ) : CubeTextureNode

TSL function for creating a non-mergeable uniform cube texture node.

**value**

The cube texture.

Default is `EmptyTexture`.

<a id="uniformFlow"></a>

### .uniformFlow( node : Node ) : ContextNode

TSL function for defining a uniformFlow context value for a given node.

**node**

The node whose dependencies should all execute within a uniform control-flow path.

<a id="uniformGroup"></a>

### .uniformGroup( name : string ) : UniformGroupNode

TSL function for creating a uniform group node with the given name.

**name**

The name of the uniform group node.

<a id="uniformTexture"></a>

### .uniformTexture( value : Texture ) : TextureNode

TSL function for creating a non-mergeable uniform texture node.

**value**

The texture.

<a id="unpack4xI8"></a>

### .unpack4xI8( value : Node.<uint> ) : Node.<ivec4>

Unpacks a `uint` into four sign-extended signed 8-bit integer components.

**value**

The packed value.

**Returns:** The unpacked signed integer vector.

<a id="unpack4xU8"></a>

### .unpack4xU8( value : Node.<uint> ) : Node.<uvec4>

Unpacks a `uint` into four zero-extended unsigned 8-bit integer components.

**value**

The packed value.

**Returns:** The unpacked unsigned integer vector.

<a id="unpackHalf2x16"></a>

### .unpackHalf2x16( value : Node.<uint> ) : Node

Unpacks a 32-bit unsigned integer into two 16-bit values, interpreted as 16-bit floating-point numbers. Returns a vec2 with both values.

**value**

The unsigned integer to be unpacked

<a id="unpackNormal"></a>

### .unpackNormal( xy : Node.<vec2> ) : Node.<vec3>

Unpacks a tangent space normal, reconstructing the Z component by projecting the X,Y coordinates onto the hemisphere. The X,Y coordinates are expected to be in the \[-1, 1\] range.

**xy**

The X,Y coordinates of the normal.

**Returns:** The resulting normal.

<a id="unpackRGBToNormal"></a>

### .unpackRGBToNormal( node : Node.<vec3> ) : Node.<vec3>

Unpacks a color value into a normal vector.

**node**

The color to unpack.

**Returns:** The direction.

<a id="unpackSnorm2x16"></a>

### .unpackSnorm2x16( value : Node.<uint> ) : Node

Unpacks a 32-bit unsigned integer into two 16-bit values, interpreted as normalized signed integers. Returns a vec2 with both values.

**value**

The unsigned integer to be unpacked

<a id="unpackSnorm4x8"></a>

### .unpackSnorm4x8( value : Node.<uint> ) : Node

Unpacks a 32-bit unsigned integer into four 8-bit values, interpreted as normalized signed integers. Returns a vec4 with all values.

**value**

The unsigned integer to be unpacked

<a id="unpackUnorm2x16"></a>

### .unpackUnorm2x16( value : Node.<uint> ) : Node

Unpacks a 32-bit unsigned integer into two 16-bit values, interpreted as normalized unsigned integers. Returns a vec2 with both values.

**value**

The unsigned integer to be unpacked

<a id="unpackUnorm4x8"></a>

### .unpackUnorm4x8( value : Node.<uint> ) : Node

Unpacks a 32-bit unsigned integer into four 8-bit values, interpreted as normalized unsigned integers. Returns a vec4 with all values.

**value**

The unsigned integer to be unpacked

<a id="unpremultiplyAlpha"></a>

### .unpremultiplyAlpha( color : Node.<vec4> ) : Node.<vec4>

Unpremultiplies the RGB channels of a color by its alpha channel.

This function is useful for converting a premultiplied alpha color back into a non-premultiplied alpha format, where the RGB values are divided by the alpha value. Unpremultiplied alpha is often used in graphics rendering for certain operations, such as compositing and image processing.

**color**

The input color with premultiplied alpha.

**Returns:** The color with non-premultiplied alpha.

<a id="userData"></a>

### .userData( name : string, inputType : string, userData : Object ) : UserDataNode

TSL function for creating a user data node.

**name**

The property name that should be referenced by the node.

**inputType**

The node data type of the reference.

**userData**

A reference to the `userData` object. If not provided, the `userData` property of the 3D object that uses the node material is evaluated.

<a id="uv"></a>

### .uv( index : number ) : AttributeNode.<vec2>

TSL function for creating an uv attribute node with the given index.

**index**

The uv index.

Default is `0`.

**Returns:** The uv attribute node.

<a id="varying"></a>

### .varying( node : Node, name : string ) : VaryingNode

TSL function for creating a varying node.

**node**

The node for which a varying should be created.

**name**

The name of the varying in the shader.

<a id="varyingProperty"></a>

### .varyingProperty( type : string, name : string, placeholderNode : Node ) : PropertyNode

TSL function for creating a varying property node.

**type**

The type of the node.

**name**

The name of the varying in the shader.

Default is `null`.

**placeholderNode**

The placeholder node if not assigned.

Default is `null`.

<a id="vertexColor"></a>

### .vertexColor( index : number ) : VertexColorNode

TSL function for creating a reference node.

**index**

The attribute index.

Default is `0`.

<a id="vertexStage"></a>

### .vertexStage( node : Node ) : VaryingNode

Computes a node in the vertex stage.

**node**

The node which should be executed in the vertex stage.

<a id="vibrance"></a>

### .vibrance( color : Node.<vec3>, adjustment : Node.<float> ) : Node.<vec3>

Selectively enhance the intensity of less saturated RGB colors. Can result in a more natural and visually appealing image with enhanced color depth compared to ColorAdjustment#saturation.

**color**

The input color.

**adjustment**

Controls the intensity of the vibrance effect.

Default is `0`.

**Returns:** The updated color.

<a id="viewZToLogarithmicDepth"></a>

### .viewZToLogarithmicDepth( viewZ : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a viewZ value to a logarithmic depth value.

**viewZ**

The viewZ node.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="viewZToOrthographicDepth"></a>

### .viewZToOrthographicDepth( viewZ : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a viewZ value to an orthographic depth value.

**viewZ**

The viewZ node.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="viewZToPerspectiveDepth"></a>

### .viewZToPerspectiveDepth( viewZ : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a viewZ value to a perspective depth value.

Note: {link https://twitter.com/gonnavis/status/1377183786949959682}.

**viewZ**

The viewZ node.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="viewZToReversedOrthographicDepth"></a>

### .viewZToReversedOrthographicDepth( viewZ : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a viewZ value to a reversed orthographic depth value.

**viewZ**

The viewZ node.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="viewZToReversedPerspectiveDepth"></a>

### .viewZToReversedPerspectiveDepth( viewZ : Node.<float>, near : Node.<float>, far : Node.<float> ) : Node.<float>

TSL function for converting a viewZ value to a reversed perspective depth value.

**viewZ**

The viewZ node.

**near**

The camera's near value.

**far**

The camera's far value.

<a id="viewportDepthTexture"></a>

### .viewportDepthTexture( uvNode : Node, levelNode : Node, depthTexture : DepthTexture ) : ViewportDepthTextureNode

TSL function for a viewport depth texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

**depthTexture**

A depth texture. If not provided, a depth texture is created automatically.

Default is `null`.

<a id="viewportMipTexture"></a>

### .viewportMipTexture( uvNode : Node, levelNode : Node, framebufferTexture : Texture ) : ViewportTextureNode

TSL function for creating a viewport texture node with enabled mipmap generation.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

**framebufferTexture**

A framebuffer texture holding the viewport data. If not provided, a framebuffer texture is created automatically.

Default is `null`.

<a id="viewportOpaqueMipTexture"></a>

### .viewportOpaqueMipTexture( uv : Node, level : Node ) : ViewportTextureNode

TSL function for creating a viewport texture node with enabled mipmap generation. The texture should only contain the opaque rendering objects.

This should be used just in transparent or transmissive materials.

**uv**

The uv node.

Default is `screenUV`.

**level**

The level node.

Default is `null`.

<a id="viewportSafeUV"></a>

### .viewportSafeUV( uv : Node.<vec2> ) : Node.<vec2>

A special version of a screen uv function that involves a depth comparison when computing the final uvs. The function mitigates visual errors when using viewport texture nodes for refraction purposes. Without this function objects in front of a refractive surface might appear on the refractive surface which is incorrect.

**uv**

Optional uv coordinates. By default `screenUV` is used.

**Returns:** The update uv coordinates.

<a id="viewportSharedTexture"></a>

### .viewportSharedTexture( uvNode : Node, levelNode : Node ) : ViewportSharedTextureNode

TSL function for creating a shared viewport texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

<a id="viewportTexture"></a>

### .viewportTexture( uvNode : Node, levelNode : Node, framebufferTexture : Texture ) : ViewportTextureNode

TSL function for creating a viewport texture node.

**uvNode**

The uv node.

Default is `screenUV`.

**levelNode**

The level node.

Default is `null`.

**framebufferTexture**

A framebuffer texture holding the viewport data. If not provided, a framebuffer texture is created automatically.

Default is `null`.

<a id="vignette"></a>

### .vignette( color : Node.<vec3>, intensity : Node.<float>, smoothness : Node.<float>, coord : Node.<vec2> ) : Node.<vec3>

Applies vignette effect to darken the edges of the screen.

**color**

The input color.

**intensity**

The intensity of the vignette (0-1).

Default is `0.4`.

**smoothness**

The smoothness of the vignette falloff.

Default is `0.5`.

**coord**

The UV coordinates to use for vignette calculation.

Default is `uv()`.

**Returns:** The color with vignette applied.

<a id="vogelDiskSample"></a>

### .vogelDiskSample( sampleIndex : Node.<int>, samplesCount : Node.<int>, phi : Node.<float> ) : Node.<vec2>

Vogel disk sampling for uniform circular distribution.

This function generates sample points distributed uniformly on a disk using the golden angle, resulting in an efficient low-discrepancy sequence for sampling. The rotation parameter (phi) allows randomizing the pattern per-pixel when combined with IGN.

**sampleIndex**

The index of the current sample (0-based).

**samplesCount**

The total number of samples.

**phi**

Rotation angle in radians (typically from IGN \* 2π).

**Returns:** A 2D point on the unit disk.

<a id="vxgi"></a>

### .vxgi( depthNode : TextureNode, normalNode : TextureNode, scene : Scene, camera : Camera, resolution : number ) : VXGINode

TSL function for creating a voxel GI effect.

**depthNode**

A texture node that represents the scene's depth.

**normalNode**

A texture node that represents the scene's view space normals.

**scene**

The scene to voxelize.

**camera**

The camera the scene is rendered with.

**resolution**

Number of voxels along the longest axis of the volume. Should not exceed `256`, higher values exceed the maximum storage buffer size of the voxelizer.

Default is `128`.

<a id="wgsl"></a>

### .wgsl( src : string, includes : Array.<Node> ) : CodeNode

TSL function for creating a WGSL code node.

**src**

The native code.

**includes**

An array of includes.

<a id="workgroupArray"></a>

### .workgroupArray( type : string, count : number ) : WorkgroupInfoNode

TSL function for creating a workgroup info node. Creates a new 'workgroup' scoped array buffer.

**type**

The data type of a 'workgroup' scoped buffer element.

**count**

The number of elements in the buffer.

Default is `0`.

<a id="workgroupBarrier"></a>

### .workgroupBarrier() : BarrierNode

TSL function for creating a workgroup barrier. All compute shader invocations must wait for each invocation within a workgroup to complete before the barrier can be surpassed.

<a id="workingToColorSpace"></a>

### .workingToColorSpace( node : Node, targetColorSpace : string ) : ColorSpaceNode

TSL function for converting a given color node from the current working color space to the given color space.

**node**

Represents the node to convert.

**targetColorSpace**

The target color space.

<a id="xor"></a>

### .xor( a : Node, b : Node ) : OperatorNode

Performs logical XOR on two nodes.

**a**

The first input.

**b**

The second input.

## Type Definitions

<a id="ConstantsInterpolationSamplingMode"></a>

### .ConstantsInterpolationSamplingMode

Represents the different interpolation sampling modes.

**NORMAL**  
string

Normal sampling mode.

**CENTROID**  
string

Centroid sampling mode.

**SAMPLE**  
string

Sample-specific sampling mode.

**FIRST**  
string

Flat interpolation using the first vertex.

**EITHER**  
string

Flat interpolation using either vertex.

<a id="ConstantsInterpolationSamplingType"></a>

### .ConstantsInterpolationSamplingType

Represents the different interpolation sampling types.

**PERSPECTIVE**  
string

Perspective-correct interpolation.

**LINEAR**  
string

Linear interpolation.

**FLAT**  
string

Flat interpolation.

<a id="ConstantsMouse"></a>

### .ConstantsMouse

This type represents mouse buttons and interaction types in context of controls.

**MIDDLE**  
number

The left mouse button.

**LEFT**  
number

The middle mouse button.

**RIGHT**  
number

The right mouse button.

**ROTATE**  
number

A rotate interaction.

**DOLLY**  
number

A dolly interaction.

**PAN**  
number

A pan interaction.

<a id="ConstantsRenderObjectRefreshType"></a>

### .ConstantsRenderObjectRefreshType

Represents the refresh types of render objects.

**NONE**  
number

No refresh required.

**SHARED**  
number

Only shared uniform buffers require an update.

**FULL**  
number

The render object requires a full refresh.

<a id="ConstantsTimestampQuery"></a>

### .ConstantsTimestampQuery

This type represents the different timestamp query types.

**COMPUTE**  
string

A `compute` timestamp query.

**RENDER**  
string

A `render` timestamp query.

<a id="ConstantsTouch"></a>

### .ConstantsTouch

This type represents touch interaction types in context of controls.

**ROTATE**  
number

A rotate interaction.

**PAN**  
number

A pan interaction.

**DOLLY\_PAN**  
number

The dolly-pan interaction.

**DOLLY\_ROTATE**  
number

A dolly-rotate interaction.

<a id="DebugConfig"></a>

### .DebugConfig

Debug configuration.

**checkShaderErrors**  
boolean

Whether shader errors should be checked or not.

**diagnostics**  
Object

Diagnostics configuration for the shader generation.

###### Properties

**keywords**  
boolean

Whether declaration names that collide with reserved keywords should be renamed or not.

**onNodeBuilderCreated**  
function

A callback function that is executed after a node builder has been created and before it is built.

**onShaderError**  
function

A callback function that is executed when a shader error happens. Only supported with WebGL 2 right now.

**getShaderAsync**  
function

Allows the get the raw shader code for the given scene, camera and 3D object.

<a id="DenoiseAlphaSource"></a>

### .DenoiseAlphaSource

<a id="DenoiseMode"></a>

### .DenoiseMode

<a id="RecurrentDenoiseNodeOptions"></a>

### .RecurrentDenoiseNodeOptions

**depth**  
[Node](Node.md).<float>

Scene depth buffer for view-space edge stopping.

Default is `null`.

**normal**  
[Node](Node.md).<vec3>

View-space normals for geometric edge stopping.

Default is `null`.

**metalRoughness**  
[Node](Node.md).<vec4>

Roughness/metalness G-buffer for specular edge stopping.

Default is `null`.

**diffuse**  
[Node](Node.md).<vec4>

Scene base color (albedo) G-buffer for chromatic edge stopping.

Default is `null`.

**raw**  
[Node](Node.md).<vec4>

Unfiltered input (e.g. raw SSR/SSGI) for secondary sampling and temporal blend.

Default is `null`.

**mode**  
[DenoiseMode](global.md#DenoiseMode)

Denoising kernel type.

Default is `'diffuse'`.

**accumulate**  
boolean

When `true`, temporally blend the spatially-denoised result (Karis-style) and write frame weight to alpha for feedback loops. When `false`, only spatial filtering is applied.

Default is `true`.

<a id="SSRNodeOptions"></a>

### .SSRNodeOptions

**stochastic**  
boolean

When `false`, traces a single mirror reflection and softens roughness with a blur pass (first-generation SSR). When `true`, varies the reflection direction per pixel with stochastic GGX rays (second-generation SSR); higher quality on rough/glossy surfaces but noisier, so it expects a temporal/spatial denoiser downstream.

Default is `false`.

**metalnessNode**  
[Node](Node.md).<float>

Per-pixel metalness. Drives GGX reflection sampling and, with `reflectNonMetals=false`, the non-metal early-out.

Default is `null`.

**specularNode**  
[Node](Node.md).<vec3>

Stochastic mode only: material normal-incidence reflectance (F0), typically an MRT `specularColorBlended` attachment (it already includes IOR, specular intensity and metalness; raw `material.specularColor` reflects too brightly). Defaults to the metalness/base-color approximation.

Default is `null`.

**specularF90Node**  
[Node](Node.md).<float>

Stochastic mode only: material grazing reflectance, typically an MRT `specularF90` attachment. Defaults to one.

Default is `null`.

**roughnessNode**  
[Node](Node.md).<float>

Per-pixel roughness. Drives GGX sampling and the blur mip selection.

Default is `null`.

**reflectNonMetals**  
boolean

Only used when `stochastic=false`. When `false`, non-metallic surfaces are discarded for a noticeable performance gain; set `true` to also reflect dielectrics (e.g. marble, polished wood, plastic).

Default is `false`.

**environmentNode**  
[Texture](Texture.md)

Equirectangular HDR environment map with CPU-side `image.data` (e.g. from RGBELoader). Not compatible with PMREM / `scene.environment` cubemaps.

Default is `null`.

**envImportanceSampling**  
boolean

When `true`, precomputes env-luminance CDF tables and uses MIS for environment misses. Build-time only.

Default is `false`.

**diffuseNode**  
[Node](Node.md)

Scene diffuse / base color. Defaults to `vec3(1)` in the shader when omitted.

Default is `null`.

**binaryRefine**  
boolean

Sub-step binary-search refinement of detected hits. Compile-time constant (baked into the shader at construction).

Default is `false`.

**camera**  
[Camera](Camera.md)

Camera the scene is rendered with. Inferred from the color pass when omitted.

Default is `null`.

<a id="ShadowMapConfig"></a>

### .ShadowMapConfig

Shadow map configuration

**enabled**  
boolean

Whether to globally enable shadows or not.

**transmitted**  
boolean

Whether to enable light transmission through non-opaque materials.

**type**  
number

The shadow map type.

<a id="TemporalReprojectMode"></a>

### .TemporalReprojectMode

<a id="TemporalReprojectNodeOptions"></a>

### .TemporalReprojectNodeOptions

**mode**  
[TemporalReprojectMode](global.md#TemporalReprojectMode)

`diffuse` for SSGI/scene colour; `specular` for SSR reflections.

Default is `'diffuse'`.

**hitPointReprojection**  
boolean

Parallax hit-point reprojection (specular mode only). Defaults to `true` in specular mode.

**accumulate**  
boolean

When `true`, history is stored in this pass (classic temporal resolve). When `false`, use [TemporalReprojectNode#setHistoryTexture](TemporalReprojectNode.md#setHistoryTexture) to read history from another pass (e.g. denoise output).

Default is `false`.

<a id="XRConfig"></a>

### .XRConfig

XR configuration.

**enabled**  
boolean

Whether to globally enable XR or not.

<a id="loopBodyCallback"></a>

### .loopBodyCallback( inputs : Object.<string, Node> )

The loop body.

**inputs**

The loop variables of the current `Loop()` call, keyed by their name.

<a id="onAnimationCallback"></a>

### .onAnimationCallback( time : DOMHighResTimeStamp, frame : XRFrame )

Animation loop parameter of `renderer.setAnimationLoop()`.

**time**

A timestamp indicating the end time of the previous frame's rendering.

**frame**

A reference to the current XR frame. Only relevant when using XR rendering.

<a id="onErrorCallback"></a>

### .onErrorCallback( error : Error )

Callback for onError in loaders.

**error**

The error which occurred during the loading process.

<a id="onProgressCallback"></a>

### .onProgressCallback( event : ProgressEvent )

Callback for onProgress in loaders.

**event**

An instance of `ProgressEvent` that represents the current loading status.

<a id="renderObjectFunction"></a>

### .renderObjectFunction( object : Object3D, scene : Scene, camera : Camera, geometry : BufferGeometry, material : Material, group : Object, lightsNode : LightsNode, clippingContext : ClippingContext, passId : string )

Callback for [Renderer#setRenderObjectFunction](Renderer.md#setRenderObjectFunction).

**object**

The 3D object.

**scene**

The scene the 3D object belongs to.

**camera**

The camera the object should be rendered with.

**geometry**

The object's geometry.

**material**

The object's material.

**group**

Only relevant for objects using multiple materials. This represents a group entry from the respective `BufferGeometry`.

**lightsNode**

The current lights node.

**clippingContext**

The clipping context.

**passId**

An optional ID for identifying the pass.

Default is `null`.

<a id="traverseCallback"></a>

### .traverseCallback( node : Node )

Callback for [Node#traverse](Node.md#traverse).

**node**

The current node.
