# RateLimiterMemory

It manages limits in **current process memory**, so keep it in mind when use it in cluster.
It expires limited keys by `setTimeout`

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