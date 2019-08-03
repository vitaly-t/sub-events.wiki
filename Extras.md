The library includes file [./src/extras.ts](https://github.com/vitaly-t/sub-events/blob/master/src/extras.ts), with examples of wrapping resources in two ways:

<details>
<summary><b>fromEvent</b>: one-to-one <em>Event</em> wrapping example</summary>

```js
/**
 * Example of one-to-one event wrapping, which in this context means:
 * - every `subscribe` results in immediate `addEventListener` call;
 * - every `cancel` results in immediate `removeEventListener` call.
 */
export function fromEvent(source: Node, event: string): SubEvent<Event> {
    const onSubscribe = (ctx: ISubContext<Event>) => {
        const handler: EventListener = e => ctx.event.emitSync(e);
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
 * Example of sharing Event-s, based on their subscription count:
 * - we call `addEventListener` whenever the first subscriber has been registered;
 * - we call `removeEventListener` after the last subscription has been cancelled.
 *
 * Such approach is suitable primarily for global resources, because we need to
 * permanently maintain our `onCount` subscription, and so we never cancel it.
 */
export function fromSharedEvent(source: Node, event: string): SubEventCount<Event> {
    const sec: SubEventCount<Event> = new SubEventCount();
    const handler: EventListener = e => sec.emitSync(e);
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
const onClick = fromEvent(document, 'click'); // creating an event

const sub = onClick.subscribe((e:Event) => {
    // handling the click event
});

sub.cancel(); // cancel subscription when no longer needed
```

This approach is generic, you can wrap any type of resource in the same way.

---

### Including the Extras

If you want to use those extra functions in your code, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/dist/src/extras';
```

Or when included directly from an HTML page:

```html
<script src="./node_modules/sub-events/dist"></script>
```

you then will have access to both functions via namespace `subEvents.extras`.
