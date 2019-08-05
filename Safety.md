If you are exposing events from a reusable library, and want to limit the clients to subscribing only, you can encapsulate events inside an event-consumer class:

```ts
import {SubEvent, Subscription, SubFunction, ISubOptions} from 'sub-events';

class EventConsumer<T> {
    private event: SubEvent<T>;

    constructor(event: SubEvent<T>) {
        this.event = event;
    }

    subscribe(cb: SubFunction<T>, options?: ISubOptions): Subscription {
        return this.event.subscribe(cb, options);
    }
}
```

Which you can use inside your event provider like this:

```ts
class MyEventProvider {
    private _event: SubEvent<string> = new SubEvent();

    readonly safeEvent: EventConsumer<string>; // safe event access

    constructor() {
        this.safeEvent = new EventConsumer(this._event);
    }
}
```

A client will only be able to subscribe to the event, and nothing else:

```ts
const p = new MyEventProvider();
const sub = p.safeEvent.subscribe((data:string) => {});
sub.cancel();
```
