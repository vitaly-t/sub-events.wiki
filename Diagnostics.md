This library has embedded features for diagnosing event subscriptions leakage.

Dead subscriptions result in memory leaking, while emitting events into dead subscriptions can result in quickly progressing loss of performance.

First step toward easy subscriptions leaking diagnostics is to [name] all your subscriptions:

```ts
const sub = event.subscribe(handler, {name: 'sub-name'});
```

[name]:https://vitaly-t.github.io/sub-events/interfaces/isuboptions.html#name
