A signal is an event that doesn't take any data. In order to create such an event, simply use type `void` explicitly:

```ts
const e = new SubEvent<void>(); // creating event-signal

e.emit(); // triggering event without data
```
