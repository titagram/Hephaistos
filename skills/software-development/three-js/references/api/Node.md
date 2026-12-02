> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Node.html.md) · [API online](https://threejs.org/docs/pages/Node.html)

*Inheritance: EventDispatcher →*

<a id="Node"></a>

# Node

Base class for all nodes.

<a id="Constructor"></a>

## Constructor

### new Node( nodeType : string )

Constructs a new node.

**nodeType**

The node type.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="assignable"></a>

### .assignable : boolean

Whether this node can be assigned. It is generated as an expression, unless it is assigned, in which case it is declared as a variable where it was created.

Default is `false`.

<a id="global"></a>

### .global : boolean

Whether this node is global or not. This property is relevant for the internal node caching system. All nodes which should be declared just once should set this flag to `true` (a typical example is [AttributeNode](AttributeNode.md)).

Default is `false`.

<a id="id"></a>

### .id : number (readonly)

The unique ID of the node.

<a id="isNode"></a>

### .isNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the node.

Default is `''`.

<a id="needsUpdate"></a>

### .needsUpdate : boolean

Set this property to `true` when the node should be regenerated.

Default is `false`.

<a id="nodeType"></a>

### .nodeType : string

The node type. This represents the result type of the node (e.g. `float` or `vec3`).

Default is `null`.

<a id="parents"></a>

### .parents : boolean

Create a list of parents for this node during the build process.

Default is `false`.

<a id="stackTrace"></a>

### .stackTrace : string

The stack trace of the node for debugging purposes.

Default is `null`.

<a id="type"></a>

### .type : string (readonly)

The type of the class. The value is usually the constructor name.

<a id="updateAfterType"></a>

### .updateAfterType : string

The update type of the node's [Node#updateAfter](#updateAfter) method. Possible values are listed in [NodeUpdateType](global.md#NodeUpdateType).

Default is `'none'`.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The update type of the node's [Node#updateBefore](#updateBefore) method. Possible values are listed in [NodeUpdateType](global.md#NodeUpdateType).

Default is `'none'`.

<a id="updateType"></a>

### .updateType : string

The update type of the node's [Node#update](#update) method. Possible values are listed in [NodeUpdateType](global.md#NodeUpdateType).

Default is `'none'`.

<a id="uuid"></a>

### .uuid : string (readonly)

The UUID of the node.

<a id="version"></a>

### .version : number (readonly)

The version of the node. The version automatically is increased when [Node#needsUpdate](#needsUpdate) is set to `true`.

Default is `0`.

## Static Properties

<a id="captureStackTrace"></a>

### .captureStackTrace : boolean

Enables or disables the automatic capturing of stack traces for nodes.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="analyze"></a>

### .analyze( builder : NodeBuilder, output : Node )

Represents the analyze stage which is the second step of the build process, see [Node#build](#build) method. This stage analyzes the node hierarchy and ensures descendent nodes are built.

**builder**

The current node builder.

**output**

The target output node.

Default is `null`.

<a id="build"></a>

### .build( builder : NodeBuilder, output : string | Node ) : Node | string

This method performs the build of a node. The behavior and return value depend on the current build stage:

*   **setup**: Prepares the node and its children for the build process. This process can also create new nodes. Returns the node itself or a variant.
*   **analyze**: Analyzes the node hierarchy for optimizations in the code generation stage. Returns `null`.
*   **generate**: Generates the shader code for the node. Returns the generated shader string.

**builder**

The current node builder.

**output**

Can be used to define the output type.

Default is `null`.

**Returns:** The result of the build process, depending on the build stage.

<a id="customCacheKey"></a>

### .customCacheKey() : number

Generate a custom cache key for this node.

**Returns:** The cache key of the node.

<a id="deserialize"></a>

### .deserialize( json : Object )

Deserializes the node from the given JSON.

**json**

The JSON object.

### .dispose()

Calling this method dispatches the `dispose` event. This event can be used to register event listeners for clean up tasks.

<a id="generate"></a>

### .generate( builder : NodeBuilder, output : string ) : string

Represents the generate stage which is the third step of the build process, see [Node#build](#build) method. This state builds the output node and returns the resulting shader string.

**builder**

The current node builder.

**output**

Can be used to define the output type.

**Returns:** The generated shader string.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder, output : string ) : string

Returns the node's type.

**builder**

The current node builder.

**output**

The output of the node.

Default is `null`.

**Returns:** The type of the node.

<a id="getArrayCount"></a>

### .getArrayCount( builder : NodeBuilder ) : number

Returns the number of elements in the node array.

**builder**

The current node builder.

**Returns:** The number of elements in the node array.

<a id="getCacheKey"></a>

### .getCacheKey( force : boolean, ignores : Set.<Node> ) : number

Returns the cache key for this node.

**force**

When set to `true`, a recomputation of the cache key is forced.

Default is `false`.

**ignores**

A set of nodes to ignore during the computation of the cache key.

Default is `null`.

**Returns:** The cache key of the node.

<a id="getChildren"></a>

### .getChildren() : Array.<Node>

Returns the child nodes of this node.

**Returns:** The child nodes.

<a id="getElementType"></a>

### .getElementType( builder : NodeBuilder ) : string

Certain types are composed of multiple elements. For example a `vec3` is composed of three `float` values. This method returns the type of these elements.

**builder**

The current node builder.

**Returns:** The type of the node.

<a id="getHash"></a>

### .getHash( builder : NodeBuilder ) : string

Returns the hash of the node which is used to identify the node. By default it's the [Node#uuid](#uuid) however derived node classes might have to overwrite this method depending on their implementation.

**builder**

The current node builder.

**Returns:** The hash.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Returns the node member type for the given name.

**builder**

The current node builder.

**name**

The name of the member.

**Returns:** The type of the node.

<a id="getNodeType"></a>

### .getNodeType( builder : NodeBuilder, output : string ) : string

Returns the node's type.

**builder**

The current node builder.

**output**

The output of the node.

Default is `null`.

**Returns:** The type of the node.

<a id="getScope"></a>

### .getScope() : Node

Returns the references to this node which is by default `this`.

**Returns:** A reference to this node.

<a id="getSerializeChildren"></a>

### .getSerializeChildren() : Generator.<Object>

Returns the child nodes as a JSON object.

**Returns:** An iterable list of serialized child objects as JSON.

<a id="getShared"></a>

### .getShared( builder : NodeBuilder ) : Node

This method is used during the build process of a node and ensures equal nodes are not built multiple times but just once. For example if `attribute( 'uv' )` is used multiple times by the user, the build process makes sure to process just the first node. It also handles node overrides if an override context is set.

**builder**

The current node builder.

**Returns:** The shared node if possible. Otherwise `this` is returned.

<a id="getUpdateAfterType"></a>

### .getUpdateAfterType( frame : NodeFrame ) : NodeUpdateType

Returns the update type of [Node#updateAfter](#updateAfter).

**frame**

The current node frame.

**Returns:** The update type.

<a id="getUpdateBeforeType"></a>

### .getUpdateBeforeType( frame : NodeFrame ) : NodeUpdateType

Returns the update type of [Node#updateBefore](#updateBefore).

**frame**

The current node frame.

**Returns:** The update type.

<a id="getUpdateType"></a>

### .getUpdateType( frame : NodeFrame ) : NodeUpdateType

Returns the update type of [Node#update](#update).

**frame**

The current node frame.

**Returns:** The update type.

<a id="isAssign"></a>

### .isAssign( builder : NodeBuilder ) : boolean

Checks if this node is the target of an assignment.

**builder**

The node builder.

**Returns:** Whether this node is assigned.

<a id="isAssignable"></a>

### .isAssignable( builder : NodeBuilder ) : boolean

Checks if this node is assignable without a forced declaration.

**builder**

The node builder.

**Returns:** Whether this node is assignable without a forced declaration.

<a id="isCacheable"></a>

### .isCacheable( builder : NodeBuilder ) : boolean

Whether this node allows caching its result in a temporary variable. Caching is enabled by default. Override this method to disable it.

**builder**

The current node builder.

**Returns:** Whether temporary caching is allowed.

<a id="isGlobal"></a>

### .isGlobal( builder : NodeBuilder ) : boolean

By default this method returns the value of the [Node#global](#global) flag. This method can be overwritten in derived classes if an analytical way is required to determine the global cache referring to the current shader-stage.

**builder**

The current node builder.

**Returns:** Whether this node is global or not.

<a id="onFrameUpdate"></a>

### .onFrameUpdate( callback : function ) : Node

Convenient method for defining [Node#update](#update). Similar to [Node#onUpdate](#onUpdate), but this method automatically sets the update type to `FRAME`.

**callback**

The update method.

**Returns:** A reference to this node.

<a id="onObjectUpdate"></a>

### .onObjectUpdate( callback : function ) : Node

Convenient method for defining [Node#update](#update). Similar to [Node#onUpdate](#onUpdate), but this method automatically sets the update type to `OBJECT`.

**callback**

The update method.

**Returns:** A reference to this node.

<a id="onReference"></a>

### .onReference( callback : function ) : Node

Convenient method for defining [Node#updateReference](#updateReference).

**callback**

The update method.

**Returns:** A reference to this node.

<a id="onRenderUpdate"></a>

### .onRenderUpdate( callback : function ) : Node

Convenient method for defining [Node#update](#update). Similar to [Node#onUpdate](#onUpdate), but this method automatically sets the update type to `RENDER`.

**callback**

The update method.

**Returns:** A reference to this node.

<a id="onUpdate"></a>

### .onUpdate( callback : function, updateType : string ) : Node

Convenient method for defining [Node#update](#update).

**callback**

The update method.

**updateType**

The update type.

**Returns:** A reference to this node.

<a id="serialize"></a>

### .serialize( json : Object )

Serializes the node to JSON.

**json**

The output JSON object.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node

Represents the setup stage which is the first step of the build process, see [Node#build](#build) method. This method is often overwritten in derived modules to prepare the node which is used as a node's output/result. If an output node is prepared, then it must be returned in the `return` statement of the derived module's setup function.

**builder**

The current node builder.

**Returns:** The output node.

<a id="toAssignable"></a>

### .toAssignable() : Node

Makes this node assignable and adds it to the current stack, so it can be declared where it was created if it is assigned later. Only use it with nodes that are not shared, see [Node#assignable](#assignable).

**Returns:** A reference to this node.

<a id="toJSON"></a>

### .toJSON( meta : Object ) : Object

Serializes the node into the three.js JSON Object/Scene format.

**meta**

An optional JSON object that already holds serialized data from other scene objects.

**Returns:** The serialized node.

<a id="traverse"></a>

### .traverse( callback : traverseCallback )

Can be used to traverse through the node's hierarchy.

**callback**

A callback that is executed per node.

<a id="update"></a>

### .update( frame : NodeFrame ) : boolean (abstract)

The method can be implemented to update the node's internal state when it is used to render an object. The [Node#updateType](#updateType) property defines how often the update is executed.

**frame**

A reference to the current node frame.

**Returns:** An optional bool that indicates whether the implementation actually performed an update or not (e.g. due to caching).

<a id="updateAfter"></a>

### .updateAfter( frame : NodeFrame ) : boolean (abstract)

The method can be implemented to update the node's internal state after it was used to render an object. The [Node#updateAfterType](#updateAfterType) property defines how often the update is executed.

**frame**

A reference to the current node frame.

**Returns:** An optional bool that indicates whether the implementation actually performed an update or not (e.g. due to caching).

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame ) : boolean (abstract)

The method can be implemented to update the node's internal state before it is used to render an object. The [Node#updateBeforeType](#updateBeforeType) property defines how often the update is executed.

**frame**

A reference to the current node frame.

**Returns:** An optional bool that indicates whether the implementation actually performed an update or not (e.g. due to caching).

<a id="updateReference"></a>

### .updateReference( state : any ) : any

Nodes might refer to other objects like materials. This method allows to dynamically update the reference to such objects based on a given state (e.g. the current node frame or builder).

**state**

This method can be invocated in different contexts so `state` can refer to any object type.

**Returns:** The updated reference.

<a id="Source"></a>

## Source

[src/nodes/core/Node.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/Node.js)
