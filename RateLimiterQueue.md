# RateLimiterQueue

Limit number of available tokens per interval with FIFO queue.

```javascript
const http = require('http');
const express = require('express');
const {RateLimiterMemory} = require('rate-limiter-flexible');

const limiterFlexible = new RateLimiterMemory({
  points: 2,
  duration: 1,
});

const limiter = new RateLimiterQueue(limiterFlexible, {
  maxQueueSize: 100,
});

const app = express();
app.get('/', async (req, res) => {
  try {
    const remainingTokens = await limiter.removeTokens(1)
    res.end(remainingTokens)
  } catch(err) {
    if (err instanceof Error) {
      res.status(400).end()
    } else {
      res.status(429).send('Too Many Requests');
    }
  }
});

const server = http.createServer(app);
server.listen(3002, () => {
  console.log('RateLimiterQueue service started');
});
```

There is `RateLimiterMemory` instance created with 2 `points` available per one second `duration` in this example. (points and tokens are the same thing in this case).

`maxQueueSize` option is set to 100. Default value is `4294967295` (2 ^ 32 - 1)

### When is `removeTokens` method rejected?
1. If the queue is full and another request tries to remove token(s), `removeTokens` immediately rejected with `RateLimiterQueueError`.
2. `removeTokens` can be also rejected with `RateLimiterQueueError`, if application tries to remove more tokens than allowed per interval.
3. If you use one of store limiter like [Redis](https://github.com/animir/node-rate-limiter-flexible/wiki/Redis), [MongoDB](https://github.com/animir/node-rate-limiter-flexible/wiki/Mongo) or any other, it may be rejected with error from store.

`RateLimiterQueueError` can be got from components of `rate-limiter-flexible`:

```javascript
const RateLimiterQueueError = require('rate-limiter-flexible/lib/component/RateLimiterQueueError')
```
### getTokensRemaining

```javascript
const Redis = require('ioredis');
const { RateLimiterRedis } = require('rate-limiter-flexible');
const redisClient = new Redis({ enableOfflineQueue: false });
const rlRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 2, // Number of tokens
  duration: 5, // Per 5 second interval
});
const rlQueue = new RateLimiterQueue(rlRedis);
rlQueue.getTokensRemaining()
  .then((tokensRemaining) => { res.end(tokensRemaining) })
  .catch((errFromStore) => { res.status(500).end() })
```
