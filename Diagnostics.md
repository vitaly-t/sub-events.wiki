This library has embedded features for diagnosing event subscriptions leakage.

Dead subscriptions result in memory leaking, while emitting events into a growing number of zombie subscriptions may result in fast performance degradation.

First step toward easy subscriptions diagnostics is to [name] all your subscriptions:

```ts
const sub = event.subscribe(handler, {name: 'sub-name'});
```

e.g. when subscribing inside a class, you would typically use `{name: MyClass.name}`.

Then use method [getStat] on the event object to pull the usage statistics that relies on subscription names. In most cases, this will immediately tell you which subscriptions are leaked and where.

---

In addition, [SubEventCount] exposes [onCount] event to help you manage and track subscriptions.

In the example below we use event [onCount] to output named events counts:

```ts
const event = new SubEventCount();

event.onCount.subscribe((info: ISubCountChange) => {
    const stat = event.getStat();
    console.log('Named Subs:', stat.named);
});

// generating subscriptions...
const sub1 = event.subscribe(()=>{}, {name: 'sub-one'});
const sub2 = event.subscribe(()=>{}, {name: 'sub-two'});
const sub3 = event.subscribe(()=>{}, {name: 'sub-two'});
```

This will log:

```sh
Named Subs: {'sub-one': 1}
Named Subs: {'sub-one': 1, 'sub-two': 1}
Named Subs: {'sub-one': 1, 'sub-two': 2}
```
And you can use option `minUse` of [getStat] to avoid logging subscriptions with low use counts.

[SubEventCount]:https://vitaly-t.github.io/sub-events/classes/subeventcount.html
[onCount]:https://vitaly-t.github.io/sub-events/classes/subeventcount.html#oncount
[getStat]:https://vitaly-t.github.io/sub-events/classes/subevent.html#getstat
[name]:https://vitaly-t.github.io/sub-events/interfaces/isuboptions.html#name
