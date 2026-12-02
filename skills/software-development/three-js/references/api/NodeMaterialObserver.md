> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeMaterialObserver.html.md) · [API online](https://threejs.org/docs/pages/NodeMaterialObserver.html)

<a id="NodeMaterialObserver"></a>

# NodeMaterialObserver

This class is used by [WebGPURenderer](WebGPURenderer.md) as management component. It's primary purpose is to determine whether render objects require a refresh right before they are going to be rendered or not.

<a id="Constructor"></a>

## Constructor

### new NodeMaterialObserver( builder : NodeBuilder )

Constructs a new node material observer.

**builder**

The node builder.

<a id="Properties"></a>

## Properties

<a id="hasAnimation"></a>

### .hasAnimation : boolean

Whether the node builder's 3D object is animated or not.

<a id="hasNode"></a>

### .hasNode : boolean

Whether the builder's context uses node objects or not.

<a id="refreshUniforms"></a>

### .refreshUniforms : Array.<string>

A list of all possible material uniforms

<a id="renderId"></a>

### .renderId : number

Holds the current render ID from the node frame.

Default is `0`.

<a id="renderObjects"></a>

### .renderObjects : WeakMap.<RenderObject, Object>

A node material can be used by more than one render object so the monitor must maintain a list of render objects.

<a id="Methods"></a>

## Methods

<a id="containsNode"></a>

### .containsNode( builder : NodeBuilder ) : boolean

Returns `true` if the node builder's context (e.g. material) uses node properties.

**builder**

The current node builder.

**Returns:** Whether the node builder's context uses node properties or not.

<a id="equals"></a>

### .equals( renderObject : RenderObject, lightsData : Array.<Light>, renderId : number ) : boolean

Returns `true` if the given render object has not changed its state.

**renderObject**

The render object.

**lightsData**

The current material lights.

**renderId**

The current render ID.

**Returns:** Whether the given render object is equal to its cached state or not.

<a id="equalsTextureTransform"></a>

### .equalsTextureTransform( transformData : Object, texture : Texture ) : boolean

Returns `true` if the uv transformation of the given texture has not changed.

**transformData**

The monitored uv transformation.

**texture**

The texture.

**Returns:** Whether the uv transformation has not changed or not.

<a id="firstInitialization"></a>

### .firstInitialization( renderObject : RenderObject ) : boolean

Returns `true` if the given render object is verified for the first time of this observer.

**renderObject**

The render object.

**Returns:** Whether the given render object is verified for the first time of this observer.

<a id="getAttributesData"></a>

### .getAttributesData( attributes : Object ) : Object

Returns an attribute data structure holding the attributes versions for monitoring.

**attributes**

The geometry attributes.

**Returns:** An object for monitoring the versions of attributes.

<a id="getGeometryData"></a>

### .getGeometryData( geometry : BufferGeometry ) : Object

Returns a geometry data structure holding the geometry property values for monitoring.

**geometry**

The geometry.

**Returns:** An object for monitoring geometry properties.

<a id="getLights"></a>

### .getLights( lightsNode : LightsNode, renderId : number ) : Array.<Object>

Returns the lights for the given lights node and render ID.

**lightsNode**

The lights node.

**renderId**

The render ID.

**Returns:** The lights for the given lights node and render ID.

<a id="getLightsData"></a>

### .getLightsData( materialLights : Array.<Light> ) : Array.<Object>

Returns the lights data for the given material lights.

**materialLights**

The material lights.

**Returns:** The lights data for the given material lights.

<a id="getMaterialData"></a>

### .getMaterialData( material : Material ) : Object

Returns a material data structure holding the material property values for monitoring.

**material**

The material.

**Returns:** An object for monitoring material properties.

<a id="getOutputTarget"></a>

### .getOutputTarget( renderer : Renderer ) : RenderTarget | CanvasTarget

Returns the current output target of the given renderer. That is the active render target or, if none is set, the output render target or the canvas target.

**renderer**

The renderer.

**Returns:** The output target.

<a id="getOutputTargetData"></a>

### .getOutputTargetData( outputTarget : RenderTarget | CanvasTarget, renderContext : RenderContext ) : Object

Returns an output target data structure holding the size of the given output target for monitoring. Its version is incremented whenever a size change is observed.

**outputTarget**

The output target.

**renderContext**

The render context.

**Returns:** An object for monitoring the output target size.

<a id="getRenderObjectData"></a>

### .getRenderObjectData( renderObject : RenderObject ) : Object

Returns monitoring data for the given render object.

**renderObject**

The render object.

**Returns:** The monitoring data.

<a id="getTextureData"></a>

### .getTextureData( texture : Texture ) : Object

Returns a texture data structure holding the texture state for monitoring.

**texture**

The texture.

**Returns:** An object for monitoring the texture.

<a id="getTextureTransformData"></a>

### .getTextureTransformData( texture : Texture ) : Object

Returns a data structure holding the uv transformation of the given texture for monitoring.

**texture**

The texture.

**Returns:** An object for monitoring the uv transformation.

<a id="hasDisposedAttributes"></a>

### .hasDisposedAttributes( renderObject : RenderObject, renderObjectData : Object ) : boolean

Returns `true` if a vertex buffer or the index of the given render object has been disposed since the last check.

**renderObject**

The render object.

**renderObjectData**

The cached render object data.

**Returns:** Whether attributes of the render object have been disposed or not.

<a id="hasDynamicInstancing"></a>

### .hasDynamicInstancing( object : Object3D ) : boolean

Returns `true` if the given 3D object uses instance buffers with dynamic draw usage. Such buffers must be uploaded once per render so the render object requires a full refresh.

**object**

The 3D object.

**Returns:** Whether the given 3D object uses instance buffers with dynamic draw usage or not.

<a id="needsRefresh"></a>

### .needsRefresh( renderObject : RenderObject, nodeFrame : NodeFrame ) : number

Checks if the given render object requires a refresh.

**renderObject**

The render object.

**nodeFrame**

The current node frame.

**Returns:** The refresh type, see [RenderObjectRefreshType](global.md#RenderObjectRefreshType).

<a id="needsVelocity"></a>

### .needsVelocity( renderer : Renderer ) : boolean

Returns `true` if the current rendering produces motion vectors.

**renderer**

The renderer.

**Returns:** Whether the current rendering produces motion vectors or not.

<a id="Source"></a>

## Source

[src/materials/nodes/manager/NodeMaterialObserver.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/manager/NodeMaterialObserver.js)
