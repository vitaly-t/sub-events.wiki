Developers often try to compare it to RXJS, which makes it a fair point starting there.

First of all, this library does not try to replace RXJS. It has a tiny footprint, with focus on events handling only, and specifics required by events.

And below is the list of features this library offers that do not exist in RXJS.

### Easy subscriptions monitoring - the key feature

By monitoring the number of subscriptions, you can optimize usage of the resource represented by the event.
See methods `fromSharedEvent` and `fromSharedEmitter` in the [examples].

You can cap the number of subscriptions, and intercept when too many subscriptions are created.

### Full control over how to emit events

For sending an event, this library offers complete flexibility, with 4 methods to choose from, so you can pick the one best suited for your event type: [emit], [emitSync], [emitSafe] and [emitSyncSafe].

### Subscriptions leakage diagnostics

See [Diagnostics], which explains how easy it is to detect leaked event subscriptions with this library.

[Diagnostics]:https://github.com/vitaly-t/sub-events/wiki/Diagnostics
[examples]:https://github.com/vitaly-t/sub-events/tree/master/examples
[emit]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emit
[emitSync]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emitsync
[emitSafe]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emitsafe
[emitSyncSafe]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emitsyncsafe

