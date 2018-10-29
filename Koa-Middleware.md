# Koa Middleware

```
const rateLimiter = new RateLimiterMemory({
  points: 5, // 5 requests for ctx.ip
  duration: 1, // per second
});

app.use(async (ctx, next) => {
  try {
    await rateLimiter.consume(ctx.ip)
    next()
  } catch (rejRes) {
    ctx.status = 429
    ctx.body = 'Too Many Requests'
  }
})
```

[See all options here](https://github.com/animir/node-rate-limiter-flexible#options)