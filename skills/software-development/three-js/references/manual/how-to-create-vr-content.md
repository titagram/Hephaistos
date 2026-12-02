# How to create VR content

> Three.js r187 · [Fonte HTML](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/manual/pages/how-to-create-vr-content.html) · [Manuale online](https://threejs.org/manual/pages/how-to-create-vr-content.html)

This guide provides a brief overview of the basic components of a web-based VR application made with three.js.

<a id="workflow"></a>

## Workflow

First, you have to include [VRButton.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/webxr/VRButton.js) into your project.

``` js
import { VRButton } from 'three/addons/webxr/VRButton.js';
```

\*VRButton.createButton()\* does two important things: It creates a button which indicates VR compatibility. Besides, it initiates a VR session if the user activates the button. The only thing you have to do is to add the following line of code to your app.

``` js
document.body.appendChild( VRButton.createButton( renderer ) );
```

Next, you have to tell your instance of `WebGLRenderer` to enable XR rendering.

``` js
renderer.xr.enabled = true;
```

Finally, you have to adjust your animation loop since we can't use our well known \*window.requestAnimationFrame()\* function. For VR projects we use `renderer.setAnimationLoop()`. The minimal code looks like this:

``` js
renderer.setAnimationLoop( function () {

  renderer.render( scene, camera );

} );
```

<a id="next-steps"></a>

## Next Steps

Have a look at one of the official WebVR examples to see this workflow in action.  
  
[WebXR / XR / ballshooter](https://threejs.org/examples/#webxr_xr_ballshooter)  
[WebXR / XR / cubes](https://threejs.org/examples/#webxr_xr_cubes)  
[WebXR / XR / dragging](https://threejs.org/examples/#webxr_xr_dragging)  
[WebXR / XR / marching cubes](https://threejs.org/examples/#webxr_xr_marchingcubes)  
[WebXR / XR / paint](https://threejs.org/examples/#webxr_xr_paint)  
[WebXR / VR / panorama_depth](https://threejs.org/examples/#webxr_vr_panorama_depth)  
[WebXR / VR / panorama](https://threejs.org/examples/#webxr_vr_panorama)  
[WebXR / VR / rollercoaster](https://threejs.org/examples/#webxr_vr_rollercoaster)  
[WebXR / VR / sandbox](https://threejs.org/examples/#webxr_vr_sandbox)  
[WebXR / VR / video](https://threejs.org/examples/#webxr_vr_video)
