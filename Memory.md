# RateLimiterMemory

It manages limits in **current process memory**, so keep it in mind when use it in cluster.
It expires limited keys by `setTimeout`. Works in browser as well.

**Note**: maximum duration for memory limiter is 2147483 seconds or about 24 days because of `setTimeout` limitation.

```javascript
const rateLimiter = new RateLimiterMemory({
  points: 6,
  duration: 1,
});
    
rateLimiter.consume(key, 2) // Consume 2 points
  .then((rateLimiterRes) => {
    // Allowed
  })
  .catch((rej) => {
    // Blocked
  });   
    
```

[See all options here](https://github.com/animir/node-rate-limiter-flexible/wiki/Options)

## Heap snapshot statistic on high traffic

![Heap snapshot Memory](https://github.com/animir/node-rate-limiter-flexible/blob/master/img/heap-memory.png)