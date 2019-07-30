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
* You might want to catch all unhandled errors coming from subscribers;
* etc.

And this is why this library includes file [./src/extras.ts](https://github.com/vitaly-t/sub-events/blob/master/src/extras.ts), to show how you can approach implementing all such details as required.
To understand the approach better, simply read the source file.

## Including the Extras

To use functions `fromEvent` or `fromSharedEvent` in TypeScript, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/extras';
```

And if you want to use them directly in JavaScript, from an HTML page, then after including it as:

```html
<script src="./node_modules/sub-events/dist"></script>
```

you will have access to both functions via namespace `subEvents.extras`.

<!--
```ts
function fromEvent(source: Node, event: string): SubEvent<Event> {
    const sub = new SubEvent<Event>();
    source.addEventListener(event, e => sub.emit(e));
    return sub;
}

fromEvent(document, 'click').subscribe((e: Event) => {
    // handle click events from the document
});
```
-->