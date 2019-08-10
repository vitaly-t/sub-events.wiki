Developers often try to compare it to RXJS, which makes it a fair point starting there.

First of all, this library does not try to replace RXJS or anything else. It has a much smaller footprint, and with focus on events handling only.

And here's the list of features it offers that do not exist in RXJS:

#### Easy subscription monitoring, as one of the key features.

By monitoring the number of subscriptions, you can optimize usage of the resource represented by the event.
See methods `fromSharedEvent` and `fromSharedEmitter` in the [examples].

You can cap the number of subscriptions, and intercept when too many subscriptions are created.

#### Subscription Leakage Diagnostics

See [Diagnostics], which explains how easy it is to detect leaked event subscriptions with this library.

[Diagnostics]:https://github.com/vitaly-t/sub-events/wiki/Diagnostics
[examples]:https://github.com/vitaly-t/sub-events/tree/master/examples
