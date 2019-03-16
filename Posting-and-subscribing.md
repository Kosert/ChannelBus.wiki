# Posting and subscribing

## Posting

To post new event you need an instance of `ChannelBus`. This library provides a simple singleton implementation of `ChannelBus` called `GlobalBus`.
For most cases you will want just one bus instance in your application, but you are free to create as many instances as you need.
Call the `post` method to dispatch an event.

```kotlin
GlobalBus.post(MyEvent())
```

An instance of any class can be used as an event.

## Subscribing

To receive events you need an instance of `EventsReceiver`. Its constructor takes an instance of `ChannelBus` as parameter.
If no `ChannelBus` is supplied it uses `GlobalBus` by default. `EventsReceveiver` class is open so you can extend it to provide your own default implementation of `ChannelBus`.

### Subscribing with high-order functions

```kotlin
val receiver = EventsReceiver()

receiver.subscribe { event: MyEvent ->
    // handle new event
}
```
### Subscribing with callback interface

```kotlin
class SomeClass : EventCallback<MyEvent> {

    val receiver = EventsReceiver()
    
    init {
        receiver.subscribe(this)
    }
    
    override fun onEvent(event: MyEvent) {
        // handle new event
    }
}
```

### Unsubscribe from future events
```kotlin
receiver.unsubscribeAll()
```

Typical usage will consist of subscribing in your Activity/Fragment `onStart` method and unsubscribing in `onStop`.
