Currently, all examples within [Extras] - for `fromEmitter` and `fromEvent` are generic - type, but they can easily support templates.

In case of `fromEmitter`, it is generic because it supports full array of arguments that can be emitted. But if only the first argument is needed, it can support a template type like this:

```ts
export function fromEmitter<T = unknown>(source: EventEmitter, event: string | symbol, options?: IEmitOptions): SubEvent<T> {
    const onSubscribe = (ctx: ISubContext<T>) => {
        const handler = (arg: T) => ctx.event.emit(arg, options);
        source.addListener(event, handler);
        ctx.data = handler; // context for the event's lifecycle
    };
    const onCancel = (ctx: ISubContext<T>) => {
        source.removeListener(event, <() => void>ctx.data);
    };
    return new SubEvent<T>({onSubscribe, onCancel});
}
```

[Extras]:https://github.com/vitaly-t/sub-events/tree/master/extras
