When you want to receive the event only once, and cancel the subscription immediately, you can do this:

```ts
const sub = event.subscribe(data => {
    sub.cancel(); // cancel this subscription

    // process data
});
```

This library makes sure that you will not receive the event until subscription has been created.
