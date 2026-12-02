> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Cache.html.md) · [API online](https://threejs.org/docs/pages/Cache.html)

<a id="Cache"></a>

# Cache

A simple caching system, used internally by [FileLoader](FileLoader.md). To enable caching across all loaders that use [FileLoader](FileLoader.md), add `THREE.Cache.enabled = true.` once in your app.

## Static Properties

<a id="enabled"></a>

### .enabled : boolean

Whether caching is enabled or not.

Default is `false`.

<a id="files"></a>

### .files : Object.<string, Object>

A dictionary that holds cached files.

## Static Methods

<a id="add"></a>

### .add( key : string, file : Object )

Adds a cache entry with a key to reference the file. If this key already holds a file, it is overwritten.

**key**

The key to reference the cached file.

**file**

The file to be cached.

### .clear()

Remove all values from the cache.

<a id="get"></a>

### .get( key : string ) : Object | undefined

Gets the cached value for the given key.

**key**

The key to reference the cached file.

**Returns:** The cached file. If the key does not exist `undefined` is returned.

<a id="remove"></a>

### .remove( key : string )

Removes the cached file associated with the given key.

**key**

The key to reference the cached file.

<a id="Source"></a>

## Source

[src/loaders/Cache.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/Cache.js)
