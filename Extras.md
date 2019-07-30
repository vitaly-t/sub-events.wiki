If you want to use functions `fromEvent` or `fromSharedEvent` in TypeScript, you can include them like this:

```ts
import {fromEvent, fromSharedEvent} from 'sub-events/extras';
```

And if you want to use them in JavaScript, from an HTML page, then after including it as:
```html
<script src="./sub-events/dist"></script>
```
you can access both functions from namespace `subEvents.extras`.
