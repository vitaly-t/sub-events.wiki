If you are exposing events from a reusable library or component, and want to limit clients to receiving events only, you can make use of generic [EventConsumer] class provided with the library.

Class [EventConsumer] encapsulates an event object, while hiding methods [emit] and [cancelAll] physically, which means even a JavaScript client won't be able to access those. But if you do not care about that, and only want to control the type within TypeScript environment, then you can instead use TypeScript's standard [Omit] template:

```ts
type EventConsumer<T = unknown, E extends SubEvent<T> = SubEvent<T>>
                                     = Omit<E, 'emit' | 'cancelAll'>;
```

[Omit]:https://www.typescriptlang.org/docs/handbook/utility-types.html#omittk
[cancelAll]:https://vitaly-t.github.io/sub-events/classes/subevent.html#cancelall
[emit]:https://vitaly-t.github.io/sub-events/classes/subevent.html#emit
[EventConsumer]:https://vitaly-t.github.io/sub-events/classes/eventconsumer.html

