A signal is an event that doesn't send any data. To create such event, use type `void` explicitly:

```ts
class Signal extends SubEvent<void> {} // reusable Signal type

const s = new Signal(); // creating event-signal

s.emit(); // emitting the signal
```

And when you need to pass in options, then you would have to use `undefined` for data:

```ts
s.emit(undefined, {schedule: EmitSchedule.next});
```

When listening for a once-off signal, see methods [once] and [toPromise].

[toPromise]:https://vitaly-t.github.io/sub-events/classes/subevent.html#topromise
[once]:https://vitaly-t.github.io/sub-events/classes/subevent.html#once
