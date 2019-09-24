See folder [examples](https://github.com/vitaly-t/sub-events/blob/master/examples) with practical examples that are shown below (not included in distribution).

## From DOM Event

Copied from [examples/from-event.ts](https://github.com/vitaly-t/sub-events/blob/master/examples/from-event.ts)

<details>
<summary><b>fromEvent</b>: one-to-one <em>Event</em> wrapping example</summary>

```js
/**
 * Example of 1-to-1 hot observable DOM `Event` wrapping:
 * - every `subscribe` results in immediate `addEventListener` call;
 * - every `cancel` results in immediate `removeEventListener` call.
 */
export function fromEvent(source: Node, event: string): SubEvent<Event> {
    const onSubscribe = (ctx: ISubContext<Event>) => {
        const handler: EventListener = e => ctx.event.emit(e);
        source.addEventListener(event, handler, false);
        ctx.data = handler; // context for the event's lifecycle
    };
    const onCancel = (ctx: ISubContext<Event>) => {
        source.removeEventListener(event, <EventListener>ctx.data, false);
    };
    return new SubEvent<Event>({onSubscribe, onCancel});
}
```
</details>

<details>
<summary><b>fromSharedEvent</b>: shared <em>Event</em> wrapping example</summary>

```js
/**
 * Example of sharing hot-observable Event-s, based on their subscription count:
 * - we call `addEventListener` whenever the first subscriber has been registered;
 * - we call `removeEventListener` after the last subscription has been cancelled.
 */
export function fromSharedEvent(source: Node, event: string): SubEventCount<Event> {
    const sec: SubEventCount<Event> = new SubEventCount();
    const handler: EventListener = e => sec.emit(e);
    sec.onCount.subscribe(info => {
        const start = info.prevCount === 0; // fresh start
        const stop = info.newCount === 0; // no subscriptions left
        if (start) {
            source.addEventListener(event, handler, false);
        } else {
            if (stop) {
                source.removeEventListener(event, handler, false);
            }
        }
    });
    return sec;
}
```
</details>

Both return an event object that can be used like this:

```js
const onClick = fromEvent(document, 'click'); // creating event

const sub = onClick.subscribe((e:Event) => {
    // handling the click event
});

sub.cancel(); // cancel subscription when no longer needed
```

## From EventEmitter

Copied from [examples/from-emitter.ts](https://github.com/vitaly-t/sub-events/blob/master/examples/from-emitter.ts)

<details>
<summary><b>fromEmitter</b>: one-to-one <em>EventEmitter</em> wrapping example</summary>

```js
/**
 * Example of 1-to-1 hot-observable `EventEmitter` wrapping:
 * - every `subscribe` results in immediate `addListener` call;
 * - every `cancel` results in immediate `removeListener` call.
 *
 * Variable number of arguments emitted with the event become an array
 * of values when they arrive into `subscribe` callback function.
 */
export function fromEmitter(source: EventEmitter, event: string | symbol): SubEvent<any[]> {
    const onSubscribe = (ctx: ISubContext<any[]>) => {
        const handler = (...args: any[]) => ctx.event.emit(args);
        source.addListener(event, handler);
        ctx.data = handler; // context for the event's lifecycle
    };
    const onCancel = (ctx: ISubContext<any[]>) => {
        source.removeListener(event, <() => void>ctx.data);
    };
    return new SubEvent<any[]>({onSubscribe, onCancel});
}
```
</details>

<details>
<summary><b>fromSharedEmitter</b>: shared <em>EventEmitter</em> wrapping example</summary>

```js
/**
 * Example of sharing a named hot observable from `EventEmitter`:
 * - we call `addListener` whenever the first subscriber has been registered;
 * - we call `removeListener` after the last subscription has been cancelled.
 *
 * Variable number of arguments emitted with the event become an array
 * of values when they arrive into `subscribe` callback function.
 */
export function fromSharedEmitter(source: EventEmitter, event: string | symbol): SubEventCount<any[]> {
    const sec: SubEventCount<any[]> = new SubEventCount();
    const handler = (...args: any[]) => sec.emit(args);
    sec.onCount.subscribe(info => {
        const start = info.prevCount === 0; // fresh start
        const stop = info.newCount === 0; // no subscriptions left
        if (start) {
            source.addListener(event, handler);
        } else {
            if (stop) {
                source.removeListener(event, handler);
            }
        }
    });
    return sec;
}
```
</details>

Both return an event object that can be used like this:

```js
const e = new EventEmitter(); // our test emitter

const onReceive = fromEmitter(e, 'receive'); // creating event

const sub = onReceive.subscribe(([one, two, three]) => {
    // will get one = 1, two = 2, three = 3
});

e.emit('receive', 1, 2, 3); // source emitter sends data

sub.cancel(); // cancel subscription when no longer needed
```

Since `EventEmitter` can emit an array of arguments, we simplified the example by replacing data with an array of values.
But you can easily modify it to accept a template type, to make subscription more strongly-typed.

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
