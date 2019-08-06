This library has embedded features for diagnosing event subscriptions leakage.

Dead subscriptions result in memory leaking, while emitting events into a growing number of dead subscriptions will result in a quickly progressing loss of performance.

First step toward easy subscriptions diagnostics is to [name] all your subscriptions:

```ts
const sub = event.subscribe(handler, {name: 'sub-name'});
```

e.g. when subscribing inside a class, you would typically use `{name: MyClass.name}`.

Then use method [getStat] to pull the usage statistics that relies on subscription names. In most cases, this will immediately tell you which subscriptions are leaked and where.

In addition, type [SubEventCount] exposes [onCount] event to help you manage and track subscriptions.

In the example below we use event [onCount] to output named event counts:

```ts
const event = new SubEventCount();

event.onCount.subscribe((info: ISubCountChange) => {
    const stat = event.getStat();
    console.log('Named Subs:', stat.named);
});
```

[SubEventCount]:https://vitaly-t.github.io/sub-events/classes/subeventcount.html
[onCount]:https://vitaly-t.github.io/sub-events/classes/subeventcount.html#oncount
[getStat]:https://vitaly-t.github.io/sub-events/classes/subevent.html#getstat
[name]:https://vitaly-t.github.io/sub-events/interfaces/isuboptions.html#name
