This library has embedded features for diagnosing event subscriptions leakage.

Leaked subscriptions result in memory leaking, while emitting events into dead subscriptions can result in quickly progressing loss of performance.

In order to easily diagnose subscription leakage, you should name all subscriptions, by setting option `name` during subscription:

```ts
const sub = event.subscribe(handler, {name: 'sub-name'});
```
