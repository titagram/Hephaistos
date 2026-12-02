> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EventDispatcher.html.md) · [API online](https://threejs.org/docs/pages/EventDispatcher.html)

<a id="EventDispatcher"></a>

# EventDispatcher

This modules allows to dispatch event objects on custom JavaScript objects.

Main repository: [eventdispatcher.js](https://github.com/mrdoob/eventdispatcher.js/)

Code Example:

## Code Example

```js
class Car extends EventDispatcher {
	start() {
		this.dispatchEvent( { type: 'start', message: 'vroom vroom!' } );
	}
};
// Using events with the custom object
const car = new Car();
car.addEventListener( 'start', function ( event ) {
	alert( event.message );
} );
car.start();
```

<a id="Constructor"></a>

## Constructor

### new EventDispatcher()

<a id="Methods"></a>

## Methods

<a id="addEventListener"></a>

### .addEventListener( type : string, listener : function )

Adds the given event listener to the given event type.

**type**

The type of event to listen to.

**listener**

The function that gets called when the event is fired.

<a id="dispatchEvent"></a>

### .dispatchEvent( event : Object )

Dispatches an event object.

**event**

The event that gets fired.

<a id="hasEventListener"></a>

### .hasEventListener( type : string, listener : function ) : boolean

Returns `true` if the given event listener has been added to the given event type.

**type**

The type of event.

**listener**

The listener to check.

**Returns:** Whether the given event listener has been added to the given event type.

<a id="removeEventListener"></a>

### .removeEventListener( type : string, listener : function )

Removes the given event listener from the given event type.

**type**

The type of event.

**listener**

The listener to remove.

<a id="Source"></a>

## Source

[src/core/EventDispatcher.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/EventDispatcher.js)
