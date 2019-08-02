A signal is an event that doesn't use any data. To create such event, use type `void` explicitly:

```ts
class Signal extends SubEvent<void> {} // reusable Signal type

const s = new Signal(); // creating event-signal

s.emit(); // emitting the signal
```
