> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightsNode.html.md) · [API online](https://threejs.org/docs/pages/LightsNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="LightsNode"></a>

# LightsNode

This node represents the scene's lighting and manages the lighting model's life cycle for the current build 3D object. It is responsible for computing the total outgoing light in a given lighting context.

<a id="Constructor"></a>

## Constructor

### new LightsNode()

Constructs a new lights node.

<a id="Properties"></a>

## Properties

<a id="global"></a>

### .global : boolean

`LightsNode` sets this property to `true` by default.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="hasLights"></a>

### .hasLights : boolean

Whether the scene has lights or not.

<a id="outgoingLightNode"></a>

### .outgoingLightNode : Node.<vec3>

A node representing the outgoing light.

<a id="totalDiffuseNode"></a>

### .totalDiffuseNode : Node.<vec3>

A node representing the total diffuse light.

<a id="totalSpecularNode"></a>

### .totalSpecularNode : Node.<vec3>

A node representing the total specular light.

<a id="Methods"></a>

## Methods

<a id="customCacheKey"></a>

### .customCacheKey() : number

Overwrites the default [Node#customCacheKey](Node.md#customCacheKey) implementation by including light data into the cache key.

**Overrides:** [Node#customCacheKey](Node.md#customCacheKey)

**Returns:** The custom cache key.

<a id="getBuiltinLights"></a>

### .getBuiltinLights() : Array.<Light>

Returns an array of the scene's lights.

The light variations are shader-dependent; if this array changes, the shader needs to be recreated.

**Returns:** The scene's lights.

<a id="getHash"></a>

### .getHash( builder : NodeBuilder ) : string

Computes a hash value for identifying the current light nodes setup.

**builder**

A reference to the current node builder.

**Overrides:** [Node#getHash](Node.md#getHash)

**Returns:** The computed hash.

<a id="getLights"></a>

### .getLights() : Array.<Light>

Returns an array of the scene's lights.

**Returns:** The scene's lights.

<a id="setLights"></a>

### .setLights( lights : Array.<Light> ) : LightsNode

Configures this node with an array of lights.

**lights**

An array of lights.

**Returns:** A reference to this node.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node.<vec3>

The implementation makes sure that for each light in the scene there is a corresponding light node. By building the light nodes and evaluating the lighting model the outgoing light is computed.

**builder**

A reference to the current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** A node representing the outgoing light.

<a id="setupDirectLight"></a>

### .setupDirectLight( builder : Object, lightNode : Object, lightData : Object )

Sets up a direct light in the lighting model.

**builder**

The builder object containing the context and stack.

**lightNode**

The light node.

**lightData**

The light object containing color and direction properties.

<a id="setupDirectRectAreaLight"></a>

### .setupDirectRectAreaLight( builder : Object, lightNode : Object, lightData : Object )

Sets up a direct rect area light in the lighting model.

**builder**

The builder object containing the context and stack.

**lightNode**

The light node.

**lightData**

The light object containing color and area light properties.

<a id="setupLights"></a>

### .setupLights( builder : NodeBuilder, lightNodes : Array.<LightingNode> )

Setups the internal lights by building all respective light nodes.

**builder**

A reference to the current node builder.

**lightNodes**

An array of lighting nodes.

<a id="setupLightsNode"></a>

### .setupLightsNode( builder : NodeBuilder ) : Array.<LightingNode>

Creates lighting nodes for each scene light. This makes it possible to further process lights in the node system.

**builder**

A reference to the current node builder.

**Returns:** The array of lighting nodes.

<a id="Source"></a>

## Source

[src/nodes/lighting/LightsNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/LightsNode.js)
