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

you can access each event via a string:

```ts
events.get('first').subscribe((data: number) => {
    // data is type-controlled
});

events.get('second').subscribe((data: string) => {
    // data is type-controlled
});

events.get('third').subscribe((data: boolean) => {
    // data is type-controlled
});
```
