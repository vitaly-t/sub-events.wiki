The library includes file [./src/extras.ts](https://github.com/vitaly-t/sub-events/blob/master/src/extras.ts), with examples of wrapping browser events in two ways:

<details>
<summary><b>fromEvent</b>: one-to-one event wrapping</summary>

```js
/**
 * Example of one-to-one event wrapping for global type Event.
 *
 * In this context, one-to-one means that every `subscribe` call results
 * in the immediate `addEventListener` call, and every `cancel` call on
 * the returned `Subscription` object results in the immediate call of
 * `removeEventListener`.
 *
 * This implementation is simplistic, just to show the general approach:
 *  - it assumes that in a browser, you would want to forward events
 *    synchronously, so it uses `emitSync`;
 *  - it does not use `emitSyncSafe` to let you accumulate errors;
 *
 *  But you can easily extend it to allow for much more flexibility.
 */
export function fromEvent(source: Node, event: string): SubEvent<Event> {
    const onSubscribe = (ctx: ISubContext<Event, EventListener>) => {
        ctx.data = e => ctx.event.emitSync(e); // our event handler
        source.addEventListener(event, ctx.data, false);
    };
    const onCancel = (ctx: ISubContext<Event, EventListener>) => {
        source.removeEventListener(event, ctx.data, false);
    };
    return new SubEvent<Event>({onSubscribe, onCancel});
}
```
</details>

<details>
<summary><b>fromSharedEvent</b>: shared event wrapping</summary>

```js
/**
 * Example of wrapping Event-s in a shared manner, based on their subscription count:
 * - we call `addEventListener` whenever the first subscriber has been registered;
 * - we call `removeEventListener` after the last subscription has been cancelled.
 *
 * Such approach is suitable primarily for globally used events, because we need to
 * permanently maintain our subscription for event `onCount`, and so we never cancel it.
 *
 * As above, it is a simplified implementation, but you can improve it easily, if needed:
 *  - it assumes that in a browser, you would want to forward events synchronously,
 *    so it uses `emitSync`;
 *  - it does not use `emitSyncSafe` to let you accumulate errors;
 */
export function fromSharedEvent(source: Node, event: string): SubEventCount<Event> {
    const sub: SubEventCount<Event> = new SubEventCount();
    const handler = (e: Event) => sub.emitSync(e);
    sub.onCount.subscribe(info => {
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
    return sub;
}
```
</details>

The result of both is an event object that can be used like this:

```js
const onClick = fromEvent(document, 'click'); // creating an event

const sub = onClick.subscribe((e:Event) => {
    // handling the click event
});

sub.cancel(); // cancel subscription when no longer needed
```

This approach is generic, applicable to all types of resources.

---

### Including the Extras

If you want to use the existing extra functions in your code, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/dist/src/extras';
```

Or when included directly from an HTML page:

```html
<script src="./node_modules/sub-events/dist"></script>
```

you then will have access to both functions via namespace `subEvents.extras`.
