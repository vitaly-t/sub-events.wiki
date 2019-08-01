Other libraries may offer separate interfaces for emitting and consuming events, arguing for safety. This library, however, keeps it simple - one class for emitting and consuming events.

The author believes that in most cases, the suggested safety is in fact a useless overhead, as you can control what is happening within your application.

The only case where protecting events may be useful is when creating a reusable library/package that exposes events. For such a case you can encapsulate event types, like in the example below.

```js
import {
    ICountOptions,
    IEventOptions,
    ISubCountChange,
    SubEvent,
    SubEventCount,
    SubFunction,
    Subscription
} from 'sub-events';

class ProtectedEvent<T> {
    private event: SubEvent<T>;

    constructor(options?: IEventOptions<T>) {
        this.event = new SubEvent<T>(options);
    }

    subscribe(cb: SubFunction<T>): Subscription {
        return this.event.subscribe(cb);
    }
}

class ProtectedEventCount<T> {
    private event: SubEventCount<T>;

    constructor(options?: ICountOptions<T>) {
        this.event = new SubEventCount<T>(options);
    }

    subscribe(cb: SubFunction<T>): Subscription {
        return this.event.subscribe(cb);
    }

    countSubscribe(cb: (info: ISubCountChange) => void): Subscription {
        return this.event.onCount.subscribe(cb);
    }
}
```
