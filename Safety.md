If you are exposing events from a reusable library, and want to limit the clients to subscribing only, you can encapsulate events inside a reusable event-consumer class:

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

    once(cb: SubFunction<T>, options?: ISubOptions): Subscription {
        return this.event.once(cb, options);
    }
}
```

Example of using it inside any kind of event provider (like a component, for example):

```ts
class MyEventProvider {

    private _event: SubEvent<string> = new SubEvent();

    readonly safeEvent: EventConsumer<string>; // safe event access

    constructor() {
        this.safeEvent = new EventConsumer(this._event);
    }
}
```

Clients of such event provider can only subscribe to the event, and nothing else:

```ts
const p = new MyEventProvider();

const sub = p.safeEvent.subscribe((data:string) => {});
sub.cancel();

p.safeEvent.once((data:string) => {});
```
