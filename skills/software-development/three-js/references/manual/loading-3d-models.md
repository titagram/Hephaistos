# Loading 3D Models

> Three.js r187 · [Fonte HTML](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/manual/pages/loading-3d-models.html) · [Manuale online](https://threejs.org/manual/pages/loading-3d-models.html)

3D models are available in hundreds of file formats, each with different purposes, assorted features, and varying complexity. Although <a href="https://github.com/mrdoob/three.js/tree/dev/examples/jsm/loaders" rel="noopener" target="_blank">three.js provides many loaders</a>, choosing the right format and workflow will save time and frustration later on. Some formats are difficult to work with, inefficient for realtime experiences, or simply not fully supported at this time.

This guide provides a workflow recommended for most users, and suggestions for what to try if things don't go as expected.

<a id="before-we-start"></a>

## Before we start

If you're new to running a local server, begin with [Installation](installation.md) first. Many common errors viewing 3D models can be avoided by hosting files correctly.

<a id="recommended-workflow"></a>

## Recommended workflow

Where possible, we recommend using glTF (GL Transmission Format). Both <span class="small">.GLB</span> and <span class="small">.GLTF</span> versions of the format are well supported. Because glTF is focused on runtime asset delivery, it is compact to transmit and fast to load. Features include meshes, materials, textures, skins, skeletons, morph targets, animations, lights, and cameras.

Public-domain glTF files are available on sites like <a href="https://sketchfab.com/models?features=downloadable&amp;sort_by=-likeCount&amp;type=models" rel="noopener" target="_blank">Sketchfab</a>, or various tools include glTF export:

- <a href="https://www.blender.org/" rel="noopener" target="_blank">Blender</a> by the Blender Foundation
- <a href="https://www.allegorithmic.com/products/substance-painter" rel="noopener" target="_blank">Substance Painter</a> by Allegorithmic
- <a href="https://www.foundry.com/products/modo" rel="noopener" target="_blank">Modo</a> by Foundry
- <a href="https://www.marmoset.co/toolbag/" rel="noopener" target="_blank">Toolbag</a> by Marmoset
- <a href="https://www.sidefx.com/products/houdini/" rel="noopener" target="_blank">Houdini</a> by SideFX
- <a href="https://labs.maxon.net/?p=3360" rel="noopener" target="_blank">Cinema 4D</a> by MAXON
- <a href="https://github.com/KhronosGroup/COLLADA2GLTF" rel="noopener" target="_blank">COLLADA2GLTF</a> by the Khronos Group
- <a href="https://github.com/facebookincubator/FBX2glTF" rel="noopener" target="_blank">FBX2GLTF</a> by Facebook
- <a href="https://github.com/AnalyticalGraphicsInc/obj2gltf" rel="noopener" target="_blank">OBJ2GLTF</a> by Analytical Graphics Inc
- …and <a href="http://github.khronos.org/glTF-Project-Explorer/" rel="noopener" target="_blank">many more</a>

If your preferred tools do not support glTF, consider requesting glTF export from the authors, or posting on <a href="https://github.com/KhronosGroup/glTF/issues/1051" rel="noopener" target="_blank">the glTF roadmap thread</a>.

When glTF is not an option, popular formats such as FBX, OBJ, or COLLADA are also available and regularly maintained.

<a id="loading"></a>

## Loading

Only a few loaders (e.g. `ObjectLoader`) are included by default with three.js — others should be added to your app individually.

``` js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
```

Once you've imported a loader, you're ready to add a model to your scene. Syntax varies among different loaders — when using another format, check the examples and documentation for that loader. For glTF, usage with global scripts would be:

``` js
const loader = new GLTFLoader();

loader.load( 'path/to/model.glb', function ( gltf ) {

  scene.add( gltf.scene );

}, undefined, function ( error ) {

  console.error( error );

} );
```

<a id="troubleshooting"></a>

## Troubleshooting

You've spent hours modeling an artisanal masterpiece, you load it into the webpage, and — oh no! 😭 It's distorted, miscolored, or missing entirely. Start with these troubleshooting steps:

1.  Check the JavaScript console for errors, and make sure you've used an `onError` callback when calling `.load()` to log the result.
2.  View the model in another application. For glTF, drag-and-drop viewers are available for <a href="https://gltf-viewer.donmccurdy.com/" rel="noopener" target="_blank">three.js</a> and <a href="https://sandbox.babylonjs.com/" rel="noopener" target="_blank">babylon.js</a>. If the model appears correctly in one or more applications, <a href="https://github.com/mrdoob/three.js/issues/new" rel="noopener" target="_blank">file a bug against three.js</a>. If the model cannot be shown in any application, we strongly encourage filing a bug with the application used to create the model.
3.  Try scaling the model up or down by a factor of 1000. Many models are scaled differently, and large models may not appear if the camera is inside the model.
4.  Try to add and position a light source. The model may be hidden in the dark.
5.  Look for failed texture requests in the network tab, like `"C:\\Path\To\Model\texture.jpg"`. Use paths relative to your model instead, such as `images/texture.jpg` — this may require editing the model file in a text editor.

<a id="asking-for-help"></a>

## Asking for help

If you've gone through the troubleshooting process above and your model still isn't working, the right approach to asking for help will get you to a solution faster. Post a question on the <a href="https://discourse.threejs.org/" rel="noopener" target="_blank">three.js forum</a> and, whenever possible, include your model (or a simpler model with the same problem) in any formats you have available. Include enough information for someone else to reproduce the issue quickly — ideally, a live demo.
