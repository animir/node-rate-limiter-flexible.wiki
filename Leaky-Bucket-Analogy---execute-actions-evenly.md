# Leaky Bucket Analogy - execute actions evenly

Every rate limiter from this package has `execEvenly` option, which has the same purpose as Leaky Bucket, except `execEvenly` doesn't implement constant leak rate. This makes impossible to set exact maximum requests per period of time as some actions can go to the next duration. It is fare to say, the maximum number of requests per period of time is x2 (double) of what is set with `duration` and `points` options.

If `execEvenly` set to `true`, it evenly delays action but consumes points immediately. It makes kind of FIFO queue using `setTimeout` function. And this works for distributed environment too.

Action is delayed by formula: `Milliseconds before points reset` / ( `Remaining Points in current duration` + 2 ) with minimum delay `duration in milliseconds` / `points`. This formula results to dynamic burst rate as it aims to divide spare time evenly before points reset.

Executing actions evenly relies to fixed window rate limiting, therefore, if the first action in duration is done and then all other actions done in 1ms before points are reset, there is no spare time to divide between them, this is where `execEvenlyMinDelayMs` takes an action. See example below.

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
  duration: 1, // per second, so default `execEvenlyMinDelayMs` is 100ms
  execEvenly: true, // delay actions evenly
};

const rateLimiterRedis = new RateLimiterRedis(opts);
```