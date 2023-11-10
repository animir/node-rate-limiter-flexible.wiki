# Koa Middleware

```javascript
const redis = require('ioredis');
const {RateLimiterRedis} = require('rate-limiter-flexible');

const redisClient = new Redis({
  host: 'redis',
  port: 6379,
  enableOfflineQueue: false,
});

const rateLimiter = new RateLimiterRedis({
  storeClient: redisClient,
  keyPrefix: 'middleware',
  points: 10, // 10 requests for ctx.ip
  duration: 1, // per 1 second
});

app.use(async (ctx, next) => {
  try {
    await rateLimiter.consume(ctx.ip)
  } catch (rejRes) {
    ctx.status = 429
    ctx.body = 'Too Many Requests'
    // Or you can throw an exception
    // ctx.throw(429, 'Too Many Requests')
    return
  }
  
  await next()
})
```

Mongo, Memcached, MySQL, PostgreSQL, Cluster or any other limiter from this package can be used as well.

[See all options here](https://github.com/animir/node-rate-limiter-flexible/wiki/Options)