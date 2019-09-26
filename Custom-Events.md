## Custom Events

It is normal to make use of a custom event class that's best suited for your app. Let's assume that you need to frequently use events with [EmitSchedule] set to `next`, plus `once` subscriptions. Example below implements a simplified event class with methods `emitNext` and `once` for that:

```ts
import {EmitSchedule, ISubOptions, SubEvent, SubFunction, Subscription} from 'sub-events';

class CustomEvent<T> extends SubEvent<T> {

    public emitNext(data: T): number {
        const schedule = EmitSchedule.next;
        return this.emit(data, {schedule});
    }

    public once(cb: SubFunction<T>, options?: ISubOptions): Subscription {
        const sub = this.subscribe((data: T) => {
            sub.cancel();
            return cb.call(options && options.thisArg, data);
        }, options);
        return sub;
    }
}
```

[EmitSchedule]:https://vitaly-t.github.io/sub-events/enums/emitschedule.html
