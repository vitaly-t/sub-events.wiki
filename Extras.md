To use functions `fromEvent` or `fromSharedEvent` in TypeScript, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/extras';
```

And if you want to use them directly in JavaScript, from an HTML page, then after including it as:

```html
<script src="./node_modules/sub-events/dist"></script>
```

you can access both functions from namespace `subEvents.extras`.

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