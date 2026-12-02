> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeMaterialLoader.html.md) · [API online](https://threejs.org/docs/pages/NodeMaterialLoader.html)

*Inheritance: Loader → MaterialLoader →*

<a id="NodeMaterialLoader"></a>

# NodeMaterialLoader

A special type of material loader for loading node materials.

<a id="Constructor"></a>

## Constructor

### new NodeMaterialLoader( manager : LoadingManager )

Constructs a new node material loader.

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

<a id="createMaterialFromType"></a>

### .createMaterialFromType( type : string ) : Node

Creates a node material from the given type.

**type**

The node material type.

**Overrides:** [MaterialLoader#createMaterialFromType](MaterialLoader.md#createMaterialFromType)

**Returns:** The created node material instance.

<a id="parse"></a>

### .parse( json : Object ) : NodeMaterial

Parses the node material from the given JSON.

**json**

The JSON definition

**Overrides:** [MaterialLoader#parse](MaterialLoader.md#parse)

**Returns:** . The parsed material.

<a id="setNodeMaterials"></a>

### .setNodeMaterials( value : Object.<string, NodeMaterial.constructor> ) : NodeLoader

Defines the dictionary of node material types.

**value**

The node material library defined as `<classname,class>`.

**Returns:** A reference to this loader.

<a id="setNodes"></a>

### .setNodes( value : Object.<string, Node.constructor> ) : NodeLoader

Defines the dictionary of node types.

**value**

The node library defined as `<classname,class>`.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[src/loaders/nodes/NodeMaterialLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/nodes/NodeMaterialLoader.js)
