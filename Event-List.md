When working with a list of events, you may decide to access them by name. Modern TypeScript lets you do this, via `keyof`, while still controlling the event's type.

```ts
class Events {
    first = new SubEvent<number>();
    second = new SubEvent<string>();
    third = new SubEvent<boolean>();

    get<K extends keyof Events>(key: K) {
        return this[key];
    }
}
```

Then after creating a class object:

```ts
const events = new Events();
```

you can access each event via a string, with each name being enforced to match the existing ones, and each subscription being strongly-typed, according to the event's name:

```ts
events.get('first').subscribe((data: number) => {
    // data is strongly-typed
});

events.get('second').subscribe((data: string) => {
    // data is strongly-typed
});

events.get('third').subscribe((data: boolean) => {
    // data is strongly-typed
});
```
