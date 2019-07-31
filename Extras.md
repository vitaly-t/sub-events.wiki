Wrapping browser events makes for a good practical example, and in the simplest form it can be implemented like this:

```ts
function fromEvent(source: Node, event: string): SubEvent<Event> {
    const sub = new SubEvent<Event>();
    source.addEventListener(event, e => sub.emit(e));
    return sub;
}
```

which then can be used like this:

```ts
fromEvent(document, 'click').subscribe((e: Event) => {
    // handle click events from the document
});
```

And while this will indeed work as expected, it is an over-simplification, for these reasons:

* You want the corresponding `removeEventListener` called when you cancel the subscription;
* You might want to share the DOM event, and not do `addEventListener` on every subscription;
* You might want to forward the event synchronously, and not asynchronously;
* You might want to catch all unhandled errors coming from subscribers.

And this is why this library includes file [./src/extras.ts](https://github.com/vitaly-t/sub-events/blob/master/src/extras.ts), to show how you can approach implementing all such details as required:

<details>
<summary><b>fromEvent</b></summary>

```js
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
<summary><b>fromSharedEvent</b></summary>

```js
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

## Including the Extras

If you want to use the extra functions in your code, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/dist/src/extras';
```

Or when included directly from an HTML page:

```html
<script src="./node_modules/sub-events/dist"></script>
```

you then will have access to both functions via namespace `subEvents.extras`.
