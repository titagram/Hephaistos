> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LoaderUtils.html.md) · [API online](https://threejs.org/docs/pages/LoaderUtils.html)

<a id="LoaderUtils"></a>

# LoaderUtils

A class with loader utility functions.

<a id="Constructor"></a>

## Constructor

### new LoaderUtils()

## Static Methods

<a id="extractUrlBase"></a>

### .extractUrlBase( url : string ) : string

Extracts the base URL from the given URL.

**url**

The URL to extract the base URL from.

**Returns:** The extracted base URL.

<a id="resolveURL"></a>

### .resolveURL( url : string, path : string ) : string

Resolves relative URLs against the given path. Absolute paths, data urls, and blob URLs will be returned as is. Invalid URLs will return an empty string.

**url**

The URL to resolve.

**path**

The base path for relative URLs to be resolved against.

**Returns:** The resolved URL.

<a id="Source"></a>

## Source

[src/loaders/LoaderUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/LoaderUtils.js)
