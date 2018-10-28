# Leaky Bucket Analogy

Every rate limiter from this package has `execEvenly` option, which works similar to Leaky Bucket. Difference is described below.

If `execEvenly` set to `true`, it evenly delays action if there are enough points to consume. It makes FIFO queue using `setTimeout` function.

Action is delayed by formula: `Milliseconds before points reset` / ( `Remaining Points in current duration` + 2 ).
This formula results to dynamic burst rate. 

```
const { RateLimiterRedis } = require('rate-limiter-flexible');
const Redis = require('ioredis');

const redisClient = new Redis({
  options: {
    enableOfflineQueue: false
  }
});

const opts = {
  storeClient: redisClient,
  points: 10, // 10 tokens
  duration: 1, // per second
  execEvenly: true, // delay actions evenly
};

const rateLimiterRedis = new RateLimiterRedis(opts);
```