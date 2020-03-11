If you are exposing events from a reusable library or component, and want to limit clients to receiving events only, you can make use of the generic [EventConsumer] class provided with the library.

Class [EventConsumer] encapsulates an event object, to hide methods [emit] and [cancelAll] physically, so even a JavaScript client can't access those. But if you only care about TypeScript type checking, then you can instead define your own `EventConsumer`, via TypeScript's standard [Omit] helper:

```ts
type EventConsumer<T = unknown, E extends SubEvent<T> = SubEvent<T>>
                   = Omit<E, 'emit' | 'cancelAll'>;
```

The [EventConsumer] example then would be updated into the following:

```ts
class MyComponent {

    private event: SubEvent<string> = new SubEvent(); // internal, send-receive event

    readonly safeEvent: EventConsumer<string>; // public, receive-only accessor

    constructor() {
        this.safeEvent = this.event;

        // clients won't have access to methods "emit" and "cancelAll" for "safeEvent",
        // unless they simply re-cast it into type "any".
    }
}
```

As per the comments in the code, with this approach clients can still do `(safeEvent as any).emit()`,
and this is why use of the pre-defined [EventConsumer] class is a safer option.

However, if you want to expose an event class derived from [SubEvent], with additional methods available
to the client, then you cannot do it via pre-defined [EventConsumer], because it has fixed, non-extendable protocol,
while the version with [Omit] approach allows it. Those are the cons and pro-s to consider.

[Omit]:https://www.typescriptlang.org/docs/handbook/utility-types.html#omittk
[cancelAll]:https://vitaly-t.github.io/sub-events/classes/subevent.html#cancelall
[emit]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emit
[EventConsumer]:https://vitaly-t.github.io/sub-events/classes/eventconsumer.html
[SubEvent]:https://vitaly-t.github.io/sub-events/classes/subevent.html

