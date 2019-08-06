This library has embedded features for diagnosing event subscriptions leakage.

Dead subscriptions result in memory leaking, while emitting events into a growing number of dead subscriptions will result in a quickly progressing loss of performance.

First step toward easy subscriptions diagnostics is to [name] all your subscriptions:

```ts
const sub = event.subscribe(handler, {name: 'sub-name'});
```
In most cases, where you are subscribing inside a class, lets say `MyClass`, you would use `{name: MyClass.constructor.name}`.


Then use method [getStat] to pull the usage statistics that relies on subscription names. In most cases, this will immediately give you enough information to understand which event subscriptions and where are not being cancelled.

[getStat]:https://vitaly-t.github.io/sub-events/classes/subevent.html#getstat
[name]:https://vitaly-t.github.io/sub-events/interfaces/isuboptions.html#name
