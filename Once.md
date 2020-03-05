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

You can also make use of method [toPromise] for once-off event handling in a simpler and more flexible way.

---

And if you want to automate such logic inside an event class, see [fromTimeout] example.

[fromTimeout]:https://github.com/vitaly-t/sub-events/blob/master/extras/src/from-timeout.ts
[toPromise]:https://vitaly-t.github.io/sub-events/classes/subevent.html#topromise

