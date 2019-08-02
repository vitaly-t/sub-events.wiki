A signal is an event that doesn't take any data. In order to create such an event, simply use type `void` explicitly:

```ts
const e = new SubEvent<void>(); // create event-signal

e.emit(); // can trigger without passing in any data
```
