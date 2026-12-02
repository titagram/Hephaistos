> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeObjectLoader.html.md) · [API online](https://threejs.org/docs/pages/NodeObjectLoader.html)

*Inheritance: Loader → ObjectLoader →*

<a id="NodeObjectLoader"></a>

# NodeObjectLoader

A special type of object loader for loading 3D objects using node materials.

<a id="Constructor"></a>

## Constructor

### new NodeObjectLoader( manager : LoadingManager )

Constructs a new node object loader.

**manager**

A reference to a loading manager.

<a id="Properties"></a>

## Properties

<a id="nodeMaterials"></a>

### .nodeMaterials : Object.<string, NodeMaterial.constructor>

Represents a dictionary of node material types.

<a id="nodes"></a>

### .nodes : Object.<string, Node.constructor>

Represents a dictionary of node types.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( json : Object, onLoad : function ) : Object3D

Parses the node objects from the given JSON.

**json**

The JSON definition

**onLoad**

The onLoad callback function.

**Overrides:** [ObjectLoader#parse](ObjectLoader.md#parse)

**Returns:** . The parsed 3D object.

<a id="parseAsync"></a>

### .parseAsync( json : Object ) : Promise.<Object3D> (async)

Async version of [NodeObjectLoader#parse](#parse).

**json**

The JSON definition

**Overrides:** [ObjectLoader#parseAsync](ObjectLoader.md#parseAsync)

**Returns:** A Promise that resolves with the parsed 3D object.

<a id="parseMaterials"></a>

### .parseMaterials( json : Object, textures : Object.<string, Texture> ) : Object.<string, NodeMaterial>

Parses the node objects from the given JSON and textures.

**json**

The JSON definition

**textures**

The texture library.

**Returns:** . The parsed materials.

<a id="parseNodes"></a>

### .parseNodes( json : Array.<Object>, textures : Object.<string, Texture> ) : Object.<string, Node>

Parses the node objects from the given JSON and textures.

**json**

The JSON definition

**textures**

The texture library.

**Returns:** . The parsed nodes.

<a id="setNodeMaterials"></a>

### .setNodeMaterials( value : Object.<string, NodeMaterial.constructor> ) : NodeObjectLoader

Defines the dictionary of node material types.

**value**

The node material library defined as `<classname,class>`.

**Returns:** A reference to this loader.

<a id="setNodes"></a>

### .setNodes( value : Object.<string, Node.constructor> ) : NodeObjectLoader

Defines the dictionary of node types.

**value**

The node library defined as `<classname,class>`.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[src/loaders/nodes/NodeObjectLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/nodes/NodeObjectLoader.js)
