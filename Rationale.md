Developers often try to compare it to RXJS, which makes it a fair point starting there.

First of all, this library does not try to replace RXJS. It has a tiny footprint, with focus on events handling only, and specifics required by events.

Below are some features of this library, not directly available in RXJS.

### Easy subscriptions monitoring

By monitoring the number of subscriptions, you can optimize usage of the resource represented by the event.
See implementations of [fromSharedEvent], [fromSharedEmitter] and [fromSharedInterval].

You can cap the number of subscriptions, and intercept when too many subscriptions are created.

### Full control over how to emit events

For sending events, this library offers generic [emit] method, which through options supports complete customization of how to emit and handle the event.

### Subscriptions leakage diagnostics

See [Diagnostics], which explains how easy it is to detect leaked event subscriptions with this library.

[fromSharedInterval]:https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-interval.ts
[fromSharedEvent]:https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-event.ts
[fromSharedEmitter]:https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-emitter.ts
[Diagnostics]:https://github.com/vitaly-t/sub-events/wiki/Diagnostics
[emit]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emit

