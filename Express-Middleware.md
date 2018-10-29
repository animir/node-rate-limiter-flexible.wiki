# Express Middleware

```
const rateLimiter = new RateLimiterMemory({
  points: 5, // 5 requests for req.connection.remoteAddress
  duration: 1, // per second
});

const rateLimiterMiddleware = (req, res, next) => {
  rateLimiter.consume(req.connection.remoteAddress)
    .then(() => {
      next();
    })
    .catch((rejRes) => {
      res.status(429).send('Too Many Requests');
    });
};
```

[See all options here](https://github.com/animir/node-rate-limiter-flexible#options)