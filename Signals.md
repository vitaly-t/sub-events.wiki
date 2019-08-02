A signal is an event that doesn't use any data. To create such event, use type `void` explicitly:

```ts
const e = new SubEvent<void>(); // creating event-signal

e.emit(); // triggering event without data
```

Or just define the type, if you use it often:

```ts
type Signal = SubEvent<void>;
```
