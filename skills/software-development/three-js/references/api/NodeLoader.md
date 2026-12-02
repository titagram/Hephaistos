> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeLoader.html.md) · [API online](https://threejs.org/docs/pages/NodeLoader.html)

*Inheritance: Loader →*

<a id="NodeLoader"></a>

# NodeLoader

A loader for loading node objects in the three.js JSON Object/Scene format.

<a id="Constructor"></a>

## Constructor

### new NodeLoader( manager : LoadingManager )

Constructs a new node loader.

**manager**

A reference to a loading manager.

<a id="Properties"></a>

## Properties

<a id="nodes"></a>

### .nodes : Object.<string, Node.constructor>

Represents a dictionary of node types.

<a id="textures"></a>

### .textures : Object.<string, Texture>

Represents a dictionary of textures.

<a id="Methods"></a>

## Methods

<a id="createNodeFromType"></a>

### .createNodeFromType( type : string ) : Node

Creates a node object from the given type.

**type**

The node type.

**Returns:** The created node instance.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : function, onError : function )

Loads the node definitions from the given URL.

**url**

The path/URL of the file to be loaded.

**onLoad**

Will be called when load completes.

**onProgress**

Will be called while load progresses.

**onError**

Will be called when errors are thrown during the loading process.

**Overrides:** [Loader#load](Loader.md#load)

<a id="parse"></a>

### .parse( json : Object ) : Node

Parses the node from the given JSON.

**json**

The JSON definition

**type**

The node type.

**uuid**

The node UUID.

**nodes**

The node dependencies.

**meta**

The meta data.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed node.

<a id="parseNodes"></a>

### .parseNodes( json : Array.<Object> ) : Object.<string, Node>

Parse the node dependencies for the loaded node.

**json**

The JSON definition

**Returns:** A dictionary with node dependencies.

<a id="setNodes"></a>

### .setNodes( value : Object.<string, Node.constructor> ) : NodeLoader

Defines the dictionary of node types.

**value**

The node library defined as `<classname,class>`.

**Returns:** A reference to this loader.

<a id="setTextures"></a>

### .setTextures( value : Object.<string, Texture> ) : NodeLoader

Defines the dictionary of textures.

**value**

The texture library defines as `<uuid,texture>`.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[src/loaders/nodes/NodeLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/nodes/NodeLoader.js)
