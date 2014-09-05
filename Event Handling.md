&lt;&lt; [[Home]]

Resplunk is event-driven, meaning that things "happen" as a result of events. Event Handling is split into two parts: processing, where the event can be changed but not the state of the program, and reacting, where the state of the program can be changed, but not the event. Processing always happens before reacting. You can also choose to only have an event processed or only have an event reacted to. Additionally, events have full support for inheritance and even multiple inheritance, so you can derive to your heart's content.

* [Processing vs Reacting](#processing-vs-reacting)
* [Order of Execution](#order-of-execution)
* [Listening to Events](#listening-to-events)
* [Calling Events](#calling-events)
* [The predefined events](#the-predefined-events)
 * [`Event`](#event)
 * [`Cancellable`](#cancellable)
 * [`Exclusive`](#exclusive)
 * [`Cloneable`](#cloneable)
 * [`Construct<>` and `Destruct<>`](#construct-and-destruct)
 * [Other](#other)
* [Implementing your own Event](#implementing-your-own-event)
 * [The Ugly Part](#the-ugly-part)
* [Event Recursion](#event-recursion)
* [Resolving Multiple Inheritance Conflicts][#resolving-multiple-inheritance-conflicts]

## Processing vs Reacting
The difference between processing and reacting is intentional, and so profound that there is no common "listener" class between processors and reactors. Processing an event means _only the event should be modified_. Trying to change the state of the application during the processing phase is _wrong_ and should never be done. Reacting is where the event can no longer be modified, but you are _expected_ to change the state of the application. The reasoning behind this is that an event might never move on from the processing phase to the reacting phase, and if you already did something because of the event during the processing phase, there is no way to know that you need to undo it.

Replunk tries to enforce the distinction between processing and reacting through const-correctness. For processing an event, the event is non-const but the processor is const. For reacting to an event, the event is const but the reactor is non-const. Additionally, some events' member functions have inversed const-correctness to mirror processing vs reacting (you may be familiar with logical-const vs bitwise-const). If you try to use `const_cast`, that's _wrong_, **even if you're going from non-const to const**. Beware implicit casts.

## Order of Execution
When events are called, the call propagates through the entire class hierarchy. The very first thing that happens is that the root `Event` class' listeners are triggered, then it moves down through the class hierarchy. With multiple inheritance, the base class listeners are triggered in order from left to right as specified. Per invocation of an event, all classes in the hierarchy get their listeners called exactly once. This logic is generated at compile time via template metaprograms, thus there is very little runtime overhead.

Example:
```plain
   0
  / \
/ / \ \
1 2 3 4
\ / \ /
 5   6
  \ /
   7
```
0 is the root `Event` class, and 7 is the fully derived type of the event instance that was called.

## Listening to [Events](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/Events.hpp)
Classes which process events derive from`resplunk::event::Processor<>`, and classes which react to events derive from `resplunk::event::Reactor<>`. There is also `LambdaProcessor<>` and `LambdaReactor<>` for the occasional time when you just need a simple lambda to handle an event. A single class can derive from multiple instantiations of the `Processor`/`Reactor` classes to listen to multiple types of events.

You should also be aware of `resplunk::event::ListenerPriority`, which you can pass to the constructors for `Processor`/`Reactor`. Priorities with lower values are executed before priorities with higher values. If multiple listeners have the same priority, they are executed in the order they began listening. You can change your priority or stop listening by calling `ignore()` from the particular `Processor`/`Reactor` and then optionally later calling `listen()` with, optionally, the priority. For extreme cases, you can use `ListenerPriority::FIRST` or `ListenerPriority::LAST`. **Note:** even with `FIRST` or `LAST` priority, less-specific listeners are always called before more-specific listeners.

Example event listener:
```cpp
using ServerEvent = resplunk::server::Server::Event;
struct MyListener
: private resplunk::event::Processor<ServerEvent>
, private resplunk::event::Reactor<ServerEvent>
{
	int blah = 0;

private:
	virtual void process(ServerEvent &e) const noexcept override
	{
		//blah is const
		//e.instance() returns const
		//you may change the event
		//you should NOT change the application state
	}
	virtual void react(ServerEvent const &e) noexcept override
	{
		//blah is non-const
		//e.instance() returns non-const
		//you may NOT change the event
		//you should change the application state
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

### [`Event`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/Event.hpp)
When you `#include "resplunk/event/Event.hpp"` you get access to `resplunk::event::Event`, which is the enforced base class of all events.

### [`Cancellable`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/Cancellable.hpp)
When you `#include "resplunk/event/Cancellable.hpp"` you get access to `resplunk::event::Cancellable`, which is the base class for all events that can be cancelled. If an event is cancelled, invoking `react()` will have no effect.

### [`Exclusive`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/Exclusive.hpp)
When you `#include "resplunk/event/Exclusive.hpp"` you get access to `resplunk::event::Exclusive`, which is the base class for all events which should have exactly either 0 or 1 reactors. During the processing phase, the last processor to `claim(reactor)` the event will ensure that the specified reactor is the only reactor which will be called for the event.

### [`Cloneable`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/Cloneable.hpp)
When you `#include "resplunk/event/Cloneable.hpp"` you get access to `resplunk::event::Cloneable`, which is the base class for all events that can be cloned. Why or when would you need to clone an event? That's for you to decide. You should consult the documentation for [`Cloneable` types](Cloning) to learn how to properly derive this event.

### [`Construct<>`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/RAII.hpp) and [`Destruct<>`](https://github.com/LB--/resplunk/blob/server/include/resplunk/event/RAII.hpp)
When you `#include "resplunk/event/RAII.hpp"` you get access to `resplunk::event::Construct`, which is a template base class for classes that need to fire an event when they are constructed. `Construct` events intentionally ignore the inheritance tree for their particular class - as they are called from constructors, the more-derived class constructors have not been called yet. Once the `Construct` event has ended, the more-derived class' constructor will call its own `Construct` event, and so on. Be aware, there's [an ugly part](#the-ugly-part).

Also when you `#include "resplunk/event/RAII.hpp"` you get access to `resplunk::event::Destruct` too, which is a template base class for classes that need to fire an event when they are destructed. `Destruct` events intentionally ignore the inheritance tree for their particular class - as they are called from destructors, the less-derived class destructors have not been called yet. Once the `Destruct` event has ended, the less-derived class' destructor will call its own `Destruct` event, and so on. Be aware, there's [an ugly part](#the-ugly-part).

### Other
As stated before, not all events are in the `resplunk::event::` namespace - they are located in or next to their respective classes. Be aware, there's [an ugly part](#the-ugly-part) for template events.

## Implementing your own Event
To implement your own kind of event, you need to derive from `resplunk::event::Implementor<>`. The first template parameter is your new event class, and the rest are all the parent event classes. For example, to create a server-specific event that can be cancelled:
```cpp
//In MyEvent.hpp
namespace MyNamespace
{
	struct MyEvent
	: resplunk::event::Implementor
	<
		MyEvent,
		resplunk::event::Cancellable,
		resplunk::server::Server::Event
	>
	{
		MyEvent(Server &s)
		: s(s)
		{
		}

		virtual Server const &instance() noexcept override
		{
			return s;
		}
		virtual Server &instance() const noexcept override
		{
			return s;
		}

	private:
		Server &s;
	};
}

//In MyEvent.cpp
RESPLUNK_EVENT(MyNamespace::MyEvent);
//Yes, it's ugly, but it's required and cannot be inside any namespace.
```
That's it! Your new event type is ready to be used. [Just be sure to reread the processing vs reacting section](https://github.com/LB--/resplunk/wiki/Event-Handling#processing-vs-reacting) before adding member functions and data members. Members which affect the state of the event itself should have normal const-correctness. Members which affect the state of the application should have _inversed_ const-correctness.

### The Ugly Part
The `resplunk::event::Implementor` class needs to store static data (`resplunk::event::Registrar`), but since it is a template, you have to manually define that static data for every instantiation of `Implementor`. You saw how to do it in the `MyEvent` example above - it's the only reason you need a source file at all. The even uglier part is that events which are templates require you to define the static data for each instantiation of them you generate. Why is this even needed at all? To be able to use resplunk as a library! Templates and libraries are notoriously tricky, as you know. Macros are a necessary evil here, unfortunately.

## Event Recursion
Although currently untested, event recursion should be fully supported.

## Resolving Multiple Inheritance Conflicts
For the most part, multiple inheritance of events should work just fine. There only case you may have issue with is when you try to inherit two or more events which override the same virtual function. With normal multiple inheritance this would not be an issue as you would just override that member function in your class and be done with it, however C++ does not consider the fact that an abstract class need not override the ambiguous virtual function and so an error occurs while instantiating the `resplunk::event::Implementor` class.

Until a future standard of C++ eventually fixes this issue, you have to help out `Implementor` by providing a class that properly inherits all the parent classes you want:
```cpp
template<typename... ParentT>
struct MyCaseSpecificResolver
: virtual ParentT...
{
	//Override the conflicting virtual functions as pure virtual
	virtual void do_stuff() noexcept override = 0;

	//These would also be considered conflicting
	virtual void process() noexcept override = 0;
	virtual void react() const noexcept override = 0;
};
```
After that, use `Iplementor` like this:
```cpp
struct MyEvent
: resplunk::event::Implementor<MyEvent, MyCaseSpecificResolver<Parent1, Parent2, Parent3>>
{
	virtual void do_stuff() noexcept override //= 0;
	{
		//...
	}
};
```