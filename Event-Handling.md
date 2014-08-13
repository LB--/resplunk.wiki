&lt;&lt; [[Home]]

Recipe Spelunker is event-driven, meaning that things "happen" as a result of events. Event Handling is split into two parts: processing, where the event can be changed but not the state of the program, and reacting, where the state of the program can be changed, but not the event. Processing always happens before reacting. You can also choose to only have an event processed or only have an event reacted to. Additionally, events have full support for inheritance and even multiple inheritance, so you can derive to your heart's content.

## Listening to [Events](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/Events.hpp)
Classes which process events derive from`resplunk::event::EventProcessor<>`, and classes which react to events derive from `resplunk::event::EventReactor<>`. There is also `LambdaEventProcessor<>` and `LambdaEventReactor<>` for the occasional time when you just need a simple lambda to handle an event. A single class can derive from multiple instantiations of the `EventProcessor`/`EventReactor` classes to listen to multiple types of events.

You should also be aware of `resplunk::event::ListenerPriority`, which you can pass to the constructors for `EventProcessor`/`EventReactor`. Priorities with lower values are executed before priorities with higher values. If multiple listeners have the same priority, they are executed in the order they began listening. You can change your priority or stop listening by calling `ignore()` from the particular `EventProcessor`/`EventReactor` and then optionally later calling `listen()` with, optionally, the priority. For extreme cases, you can use `ListenerPriority::FIRST` or `ListenerPriority::LAST`.

Example event listener:
```cpp
struct MyListener
: private resplunk::event::EventProcessor<SomeEvent>
, private resplunk::event::EventReactor<SomeEvent>
{
	//

private:
	virtual void onEvent(SomeEvent &e) const noexcept override
	{
		//process event
	}
	virtual void onEvent(SomeEvent const &e) noexcept override
	{
		//react to event
	}
};
```
Take note of the differing locations of the keyword `const`. For processing events, the member function is `const`. For reacting to events, the events themselves are `const`.

## Calling Events
You can invoke `call()` to have any event be both `process()`ed and `react()`ed to. Events are called for the least derived classes first before moving on to more specific handling for more derived classes and finally reaching the most derived class.

Example:
```cpp
SomeEvent{/**/}.call();
```

## The predefined events
For your convenience some types of events are defined for you, or they are necessary for the functionality of resplunk. Not all predefined events are in the `resplunk::event::` namespace - instead they are located within their respective classes or namespaces. Most predefined events are abstract and require you to derive them with your own events, which you will see how do do in the next section.

### [`Event`](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/Event.hpp)
When you `#include "resplunk/event/Event.hpp"` you get access to `resplunk::event::Event`, which is the enforced base class of all events.

### [`CancellableEvent`](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/CancellableEvent.hpp)
When you `#include "resplunk/event/CancellableEvent.hpp"` you get access to `resplunk::event::CancellableEvent`, which is the base class for all events that can be cancelled. If an event is cancelled, invoking `react()` will have no effect.

### [`CloneableEvent<>`](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/CloneableEvent.hpp)
When you `#include "resplunk/event/CloneableEvent.hpp"` you get access to `resplunk::event::CloneableEvent`, which is the base class for all events that can be cloned. Why or when would you need to clone an event? That's for you to decide. You should consult the documentation for [`Cloneable` types](Cloning) to learn how to properly derive this event.

### [`ConstructEvent<>`](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/ConstructEvent.hpp)
When you `#include "resplunk/event/ConstructEvent.hpp"` you get access to `resplunk::event::ConstructEvent`, which is a template base class for classes that need to fire an event when they are constructed. `ConstructEvent`s intentionally ignore the inheritance tree for their particular class - as they are called from constructors, the more-derived class constructors have not been called yet. Once the `ConstructEvent` has ended, the more-derived class' constructor will call its own `ConstructEvent`, and so on.

### [`DestructEvent<>`](https://github.com/LB--/Recipe-Spelunker/blob/server/include/resplunk/event/DestructEvent.hpp)
When you `#include "resplunk/event/ConstructEvent.hpp"` you get access to `resplunk::event::ConstructEvent`, which is a template base class for classes that need to fire an event when they are destructed. `DestructEvent`s intentionally ignore the inheritance tree for their particular class - as they are called from destructors, the less-derived class destructors have not been called yet. Once the `DestructEvent` has ended, the less-derived class' constructor will call its own `DestructEvent`, and so on.

### Other
As stated before, not all events are in the `resplunk::event::` namespace - they are located in or next to their respective classes.

## Implementing your own Event
To implement your own kind of event, you need to derive from `resplunk::event::EventImplementor<>`. The first template parameter is your new event class, and the rest are all the parent event classes. For example, to create a server-specific event that can be cancelled:
```cpp
struct MyEvent
: resplunk::event::EventImplementor
<
	MyEvent,
	resplunk::event::CanellableEvent,
	resplunk::server::Server::SpecificEvent
>
{
	MyEvent(resplunk::server::Server &s)
	: resplunk::server::Server::Specific(s)
	{
	}
};
```
That's it! Your new event type is ready to be used.

## Event Recursion
Although currently untested, event recursion should be fully supported.