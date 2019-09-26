See also folder [extras](https://github.com/vitaly-t/sub-events/blob/master/extras) with practical event wrappers for popular hot observables.

## From DOM Event

DOM `Event` wrapper `fromEvent` (see [extras/src/from-event.ts](https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-event.ts)) can be used like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/ext';

const onClick = fromEvent(document, 'click'); // creating 'click' event

const sub = onClick.subscribe((e:Event) => {
    // handling the 'click' event
});

sub.cancel(); // cancel subscription when no longer needed
```

And to share DOM events across all subscribers, use `fromSharedEvent` instead.

## From EventEmitter

`EventEmitter` wrapper (see [extras/src/from-emitter.ts](https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-emitter.ts)) can be used as follows:

```ts
import {fromEmitter, fromSharedEmitter} from 'sub-events/ext';

const e = new EventEmitter(); // our test emitter

const onReceive = fromEmitter(e, 'receive'); // creating 'receive' event

const sub = onReceive.subscribe(([one, two, three]) => {
    // will get one = 1, two = 2, three = 3
});

e.emit('receive', 1, 2, 3); // source emitter sends data

sub.cancel(); // cancel subscription when no longer needed
```

And to share events across all subscribers, use `fromSharedEmitter` instead.

Since `EventEmitter` can emit an array of arguments, we simplified the example by replacing data with an array of values.
But you can easily modify it to accept a template type, to make subscription more strongly-typed.

## From Interval

Interval wrapper `fromInterval` (see [extras/src/from-interval.ts](https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-interval.ts)) can be used like this:

```ts
import {fromInterval, fromSharedInterval} from 'sub-events/ext';

const onInterval = fromInterval(1000); // creating interval event

const sub = onInterval.subscribe((count: number) => {
    // handling the interval event
});

sub.cancel(); // cancel subscription when no longer needed
```

And to share interval events across all subscribers, use `fromSharedInterval` instead.

## From Timeout

Timeout wrapper `fromTimeout` (see [extras/src/from-timeout.ts](https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-timeout.ts)) can be used like this:

```ts
import {fromTimeout, TimeoutEvent} from 'sub-events/ext';

const onTimeout: TimeoutEvent = fromTimeout(1000); // creating 1-second timeout event

const sub = onTimeout.subscribe(() => {
    // handling the timeout event
});

// Timeout event auto-cancels the subscription. You would only call
// 'cancel' yourself, if you want to stop the event from happening:
sub.cancel();
```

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
