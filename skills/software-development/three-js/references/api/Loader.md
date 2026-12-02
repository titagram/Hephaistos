> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Loader.html.md) · [API online](https://threejs.org/docs/pages/Loader.html)

<a id="Loader"></a>

# Loader

Abstract base class for loaders.

<a id="Constructor"></a>

## Constructor

### new Loader( manager : LoadingManager ) (abstract)

Constructs a new loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="cache"></a>

### .cache : 'default' | 'no-store' | 'reload' | 'no-cache' | 'force-cache'

The HTTP cache mode passed to `fetch()`. This does not affect [Cache](Cache.md) or loaders using `HTMLImageElement`.

Default is `'default'`.

<a id="crossOrigin"></a>

### .crossOrigin : string

The crossOrigin string to implement CORS for loading the url from a different domain that allows CORS.

Default is `'anonymous'`.

<a id="manager"></a>

### .manager : LoadingManager

The loading manager.

Default is `DefaultLoadingManager`.

<a id="path"></a>

### .path : string

The base path from which the asset will be loaded.

<a id="priority"></a>

### .priority : 'high' | 'low' | 'auto'

The request priority hint. Image loaders use `HTMLImageElement.fetchPriority`.

Default is `'auto'`.

<a id="requestHeader"></a>

### .requestHeader : Object.<string, any>

The [request header](https://developer.mozilla.org/en-US/docs/Glossary/Request_header) used in HTTP request.

<a id="resourcePath"></a>

### .resourcePath : string

The base path from which additional resources like textures will be loaded.

<a id="withCredentials"></a>

### .withCredentials : boolean

Whether the XMLHttpRequest uses credentials.

Default is `false`.

## Static Properties

<a id="DEFAULT_MATERIAL_NAME"></a>

### .DEFAULT_MATERIAL_NAME : string

The default material name that is used by loaders when creating materials for loaded 3D objects.

Note: Not all loaders might honor this setting.

Default is `'__DEFAULT'`.

<a id="Methods"></a>

## Methods

<a id="abort"></a>

### .abort() : Loader (abstract)

This method can be implemented in loaders for aborting ongoing requests.

**Returns:** A reference to this instance.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback ) (abstract)

This method needs to be implemented by all concrete loaders. It holds the logic for loading assets from the backend.

**url**

The path/URL of the file to be loaded.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

<a id="loadAsync"></a>

### .loadAsync( url : string, onProgress : onProgressCallback ) : Promise

A async version of [Loader#load](#load).

**url**

The path/URL of the file to be loaded.

**onProgress**

Executed while the loading is in progress.

**Returns:** A Promise that resolves when the asset has been loaded.

<a id="parse"></a>

### .parse( data : any ) (abstract)

This method needs to be implemented by all concrete loaders. It holds the logic for parsing the asset into three.js entities.

**data**

The data to parse.

<a id="setCache"></a>

### .setCache( value : 'default' | 'no-store' | 'reload' | 'no-cache' | 'force-cache' ) : Loader

Sets the HTTP cache mode for fetch requests. `no-cache` revalidates cached responses; `no-store` bypasses the HTTP cache. This does not affect [Cache](Cache.md) or image element requests.

**value**

The HTTP cache mode.

**Returns:** A reference to this instance.

<a id="setCrossOrigin"></a>

### .setCrossOrigin( crossOrigin : string ) : Loader

Sets the `crossOrigin` String to implement CORS for loading the URL from a different domain that allows CORS.

**crossOrigin**

The `crossOrigin` value.

**Returns:** A reference to this instance.

<a id="setPath"></a>

### .setPath( path : string ) : Loader

Sets the base path for the asset.

**path**

The base path.

**Returns:** A reference to this instance.

<a id="setPriority"></a>

### .setPriority( value : 'high' | 'low' | 'auto' ) : Loader

Sets a browser scheduling hint. Browsers may ignore this hint. Internally created loaders inherit it. Loaders supplied by the application (for example decoder loaders or loading manager handlers) retain their own settings.

**value**

The request priority hint.

**Returns:** A reference to this instance.

<a id="setRequestHeader"></a>

### .setRequestHeader( requestHeader : Object ) : Loader

Sets the given request header.

**requestHeader**

A [request header](https://developer.mozilla.org/en-US/docs/Glossary/Request_header) for configuring the HTTP request.

**Returns:** A reference to this instance.

<a id="setResourcePath"></a>

### .setResourcePath( resourcePath : string ) : Loader

Sets the base path for dependent resources like textures.

**resourcePath**

The resource path.

**Returns:** A reference to this instance.

<a id="setWithCredentials"></a>

### .setWithCredentials( value : boolean ) : Loader

Whether the XMLHttpRequest uses credentials such as cookies, authorization headers or TLS client certificates, see [XMLHttpRequest.withCredentials](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials).

Note: This setting has no effect if you are loading files locally or from the same domain.

**value**

The `withCredentials` value.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/loaders/Loader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/Loader.js)
