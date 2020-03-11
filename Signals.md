A signal is an event that doesn't send any data. To create such event, use type `void` explicitly:

```ts
class Signal extends SubEvent<void> {} // reusable Signal type

const s = new Signal(); // creating event-signal

s.emit(); // emitting the signal
```

And when you need to pass in options, your data will have to be `null` or `undefined`:

```ts
s.emit(null, {schedule: EmitSchedule.next});

s.emit(undefined, {schedule: EmitSchedule.next});
```

Or you can implement your own, signal-specific `trigger` method:

```ts
import {SubEvent, IEmitOptions} from 'sub-events';

class Signal extends SubEvent<void> {

    trigger(options?: IEmitOptions) {
        return this.emit(undefined, options);
    }
}
```

When listening for a once-off signal, see also methods [once] and [toPromise].

[toPromise]:https://vitaly-t.github.io/sub-events/classes/subevent.html#topromise
[once]:https://vitaly-t.github.io/sub-events/classes/subevent.html#once
