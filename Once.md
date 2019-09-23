When you want to receive the event only once, and then cancel the subscription, you can do this:

```ts
const sub = event.subscribe(data => {
    sub.cancel(); // cancel the subscription

    // process data
});
```

This library makes sure that you:

1. will receive no events until method `subscribe` returns;
2. can cancel the subscription while processing its events;
3. will receive no events after cancelling the subscription.

And for a complete example, see [fromTimeout] implementation.

[fromTimeout]:https://github.com/vitaly-t/sub-events/blob/master/examples/from-timeout.ts
