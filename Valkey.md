# RateLimiterValkey

## Usage

```javascript
const { RateLimiterValkey } = require('rate-limiter-flexible')
const Valkey = require('iovalkey')
const valkeyClient = new Valkey({
      port: 8080,
      host: '127.0.0.1',
    });

const opts = {
  storeClient: redisClient,
  points: 5, // Number of points
  duration: 1, // Per second
};

const rateLimiterValkey = new RateLimiterValkey(opts)

rateLimiterValkey.consume(userEmail)
    .then((rateLimiterRes) => {
      // ... Some app logic here ...
    })
    .catch((rejRes) => {
      if (rejRes instanceof Error) {
        // Some error
        // Never happen if `insuranceLimiter` is set up
        // Decide what to do with it in another case
      } else {
        // Can't consume
        // If there is no error, rateLimiterRedis promise rejected with number of ms before next request allowed
        const secs = Math.round(rejRes.msBeforeNext / 1000) || 1
        res.set('Retry-After', String(secs))
        res.status(429).send('Too Many Requests')
      }
    });
```

[See all options here](https://github.com/animir/node-rate-limiter-flexible/wiki/Options)