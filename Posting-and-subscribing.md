# Posting and subscribing

## Posting an event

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

## Event retaining

Last event of each type is retained in the channel by default. When a new receiver subscribes to this event type, its callback is immediately called with the retained event instance.
If you don't want to retain events, there are a few ways to alter this behaviour.

### Post without retaining
`ChannelBus.post` takes an additional `retain` Boolean parameter which is `true` by default.
If you pass `false` the channel will be cleared after dispatching this event.
```kotlin
GlobalBus.post(MyEvent(), retain = false)
```

### Subscribe skipping retained event
All subscribe methods also take an additional `skipRetained` Boolean parameter which is `false` by default.
If set to `true`, callback will not be called for event retained in the channel.
Use this method if you don't want the immediate callback but still wish for the channel to retain events.
```kotlin
receiver.subscribe(skipRetained = true) { event: MyEvent ->
   
}
```

### Manually remove retained event
If your event's data became obsolete, you can manually remove it from its channel.
```kotlin
GlobalBus.dropEvent(MyEvent::class.java)
```

