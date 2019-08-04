Other libraries may offer separate interfaces for emitting and consuming events, arguing for safety. This library, however, keeps it simple - one class for emitting and consuming events.

The author believes that in most cases, the suggested safety is in fact a useless overhead, as you can control what is happening within your application.

The only case where protecting events may be useful is when creating a reusable library/package that exposes events. For such a case you can create a very simple event consumer:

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

Any client will only be able to subscribe to the event, and nothing else:

```ts
const p = new MyEventProvider();
const sub = p.safeEvent.subscribe((data:string) => {});
sub.cancel();
```
