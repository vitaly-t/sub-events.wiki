Other libraries may offer separate interfaces for emitting and consuming events, arguing for safety. This library, however, keeps it simple - one class for emitting and consuming events.

The author believes that in most cases, the suggested safety is in fact a useless overhead, as you can control what is happening within your application.

The only case where protecting events may be useful is when creating a reusable library/package that exposes events. For such a case you can create a very simple event consumer:

```ts
class EventConsumer<T> {
    private event: SubEvent<T>;

    constructor(event: SubEvent<T>) {
        this.event = event;
    }

    subscribe(cb: SubFunction<T>): Subscription {
        return this.event.subscribe(cb);
    }
}
```

Which you then can use inside your event provider like this:

```ts
class MyEventProvider {
    private _event: SubEvent<string> = new SubEvent();

    readonly safeEvent: EventConsumer<string>; // safe event accessor

    constructor() {
        this.safeEvent = new EventConsumer<string>(this._event);
    }
}
```