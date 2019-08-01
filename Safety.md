Other libraries may offer separate interfaces for emitting and consuming events, arguing for safety. This library, however, keeps it simple - one class for emitting and consuming events.

The author believes that in most cases, the suggested safety is in fact a useless overhead, as you can control what is happening within your application.

The only case where protecting events may be useful is when creating a reusable library/package that exposes events. For such a case you can encapsulate event types, like in the examples below.

<details>
<summary>Encapsulating <b>SubEvent</b></summary>

```js
import {SubEvent, IEventOptions, SubFunction, Subscription} from 'sub-events';

class SecureEvent<T> {
    private event: SubEvent<T>;

    constructor(options?: IEventOptions<T>) {
        this.event = new SubEvent<T>(options);
    }

    subscribe(cb: SubFunction<T>): Subscription {
        return this.event.subscribe(cb);
    }
}
```
</details>

<details>
<summary>Encapsulating <b>SubEventCount</b></summary>

```js
import {SubEventCount, ICountOptions, ISubCountChange, SubFunction,
        Subscription} from 'sub-events';

class SecureEventCount<T> {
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
</details>

