# How to protect API endpoints

All examples are written for ExpressJS and Redis store, but the same idea can be applied to any Koa, Hapi or custom NodeJS application with any limiter from this package.

* [Create rate limiter](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#create-simple-rate-limiter-and-consume-points-on-entry-point)
* [Login endpoint protection](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#login-endpoint-protection)
* [Different limits for authorized users](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#authorized-and-not-authorized-users)
* [Different limits for different parts of application](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#different-limits-for-different-parts-of-application)
* [Apply in-memory Block Strategy](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#apply-in-memory-block-strategy-for-better-protection)
* [Setup Insurance Strategy](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#apply-in-memory-block-strategy-for-better-protection)

## Create rate limiter and consume points on every request

Any store limiter like Mongo, MySQL, etc can be used for distributed environment as well.

```
const express = require('express');
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

const app = express();

const rateLimiterRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 10, // Number of points
  duration: 1, // Per second
});

const rateLimiterMiddleware = (req, res, next) => {
   rateLimiterRedis.consume(req.connection.remoteAddress)
      .then(() => {
          next();
      })
      .catch(_ => {
          res.status(429).send('Too Many Requests');
      });
   };

app.use(rateLimiterMiddleware);
```

Rate limiter consumes 1 point by IP for every request to an application. This limits a user to make only 10 requests per second. It works in distributed environments as it stores all limits on Redis. 

Memory limiter can be used if application is launched as single process.

Cluster limiter is available for application launched on single server.

## Login endpoint protection

It should be rate limited against hundreds requests per second and brute force attacks.

Create two separate limiters for that, consume points on every request from the first and consume points on wrong login attempt from the second.

Check amount of consumed points before every login request processing.

```
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

// Maximum 10 requests per second
const rateLimiter = new RateLimiterRedis({
  redis: redisClient,
  points: 10,
  duration: 1,
});

const maxWrongAttemptsPerMinute = 5;
const rateLimiterBrute = new RateLimiterRedis({
  redis: redisClient,
  keyPrefix: 'rl_login_brute',
  points: maxWrongAttemptsPerMinute,
  duration: 60,
  blockDuration: 60 * 10, // Block for 10 minutes, if 5 wrong attempts per minute
});

app.post('/login', (req, res) => {
  // Check if key is blocked on brute force limiter 
  // and consume 1 point for every request from another limiter
  Promise.all([
    rateLimiterBrute.get(req.connection.remoteAddress),
    rateLimiter.consume(req.connection.remoteAddress)
  ])
    .then(resAll => {
      const [getPointsBruteRes] = resAll;

      // If consumed more than allowed by brute force limiter
      if (getPointsBruteRes !== null && getPointsBruteRes.remainingPoints <= 0) {
        const secs = Math.round(getPointsBruteRes.msBeforeNext / 1000) || 1;
        res.set('Retry-After', String(secs));
        res.status(429).send('Too Many Requests');
      } else {
        const user = login(req.body.email, req.body.password);
        if (!user.isLoggedIn) {

          // Consume from brute limiter on wrong attempt
          rateLimiterBrute.consume(req.connection.remoteAddress)
            .then((rlBruteRes) => {
              console.log(rlBruteRes);
              res.end('email or password is wrong');
            })
            .catch(() => {

              // Some Redis error, if `insuranceLimiter` is not set
              res.status(500);
            })
        } else {
          // Optionally points may be reset with rateLimiterBrute.reward(req.connection.remoteAddress, 5) if necessary
          res.end('authorized');
        }
      }
    })
    .catch(rej => {

      // Two reasons to get here:
      // 1. Consumed more than 10 points per second
      // 2. Any Redis error, if it is not covered by `insuranceLimiter`
      if (rej instanceof Error) {
        res.status(500);
      } else {
        res.status(429).send('Too Many Requests');
      }
    });
});
```

## Authorized and not authorized users

Sometimes it is reasonable to make the difference between authorized and not authorized requests. For example, an application must provide public access as well as serve for registered and authorized users with different limits.

```
const express = require('express');
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

const app = express();

const rateLimiterRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 300, // Number of points
  duration: 60, // Per 60 seconds
});

// req.userId should be set by someAuthMiddleware. It is up to you, how to do that
app.use(someAuthMiddleware);

const rateLimiterMiddleware = (req, res, next) => {
   // req.userId should be set
   const key = req.userId ? req.userId : req.connection.remoteAddress;
   const pointsToConsume = req.userId ? 1 : 30;
   rateLimiterRedis.consume(key, pointsToConsume)
      .then(() => {
          next();
      })
      .catch(_ => {
          res.status(429).send('Too Many Requests');
      });
   };

app.use(rateLimiterMiddleware);
```

This example not ideally clean, because in some weird cases `userId` may be equal to `remoteAddress`. Make sure this never happens.

It consumes 30 points for every not authorized request or 1 points, if application recognised a user by ID.

## Different limits for different parts of application

This can be achieved by creating of independent limiters.

```
const express = require('express');
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

const app = express();

const rateLimiterRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 300, // Number of points
  duration: 60, // Per 60 seconds
});

const rateLimiterRedisReports = new RateLimiterRedis({
  keyPrefix: 'rlreports',
  storeClient: redisClient,
  points: 10, // Only 10 points for reports per user
  duration: 60, // Per 60 seconds
});

// req.userId should be set by someAuthMiddleware. It is up to you, how to do that
app.use(someAuthMiddleware);

const rateLimiterMiddleware = (req, res, next) => {
   const key = req.userId ? req.userId : req.connection.remoteAddress;
   if (req.path.indexOf('/report') === 0) {
       const pointsToConsume = req.userId ? 1 : 5;
       rateLimiterRedisReports.consume(key, pointsToConsume)
          .then(() => {
              next();
          })
          .catch(_ => {
              res.status(429).send('Too Many Requests');
          });
   } else {
       const pointsToConsume = req.userId ? 1 : 30;
       rateLimiterRedis.consume(key, pointsToConsume)
          .then(() => {
              next();
          })
          .catch(_ => {
              res.status(429).send('Too Many Requests');
          });
   };
}
app.use(rateLimiterMiddleware);
```

Different limiters can be set on per endpoint level as well. It is all up to requirements.

## Apply in-memory Block Strategy for better protection

Even if an application is protected with really fast store like Redis to store limits, there is still a way to brake it by massive amount of requests per second.

You should setup Block Strategy to protect against that.

```
const express = require('express');
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

const app = express();

const rateLimiterRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 300, // Number of points
  duration: 60, // Per 60 seconds,
  inmemoryBlockOnConsumed: 301, // If userId or IP consume >300 points per minute
  inmemoryBlockDuration: 60, // Block it for a minute in memory, so no requests go to Redis
});

// req.userId should be set by someAuthMiddleware. It is up to you, how to do that
app.use(someAuthMiddleware);

const rateLimiterMiddleware = (req, res, next) => {
   // req.userId should be set
   const key = req.userId ? req.userId : req.connection.remoteAddress;
   const pointsToConsume = req.userId ? 1 : 30;
   rateLimiterRedis.consume(key, pointsToConsume)
      .then(() => {
          next();
      })
      .catch(_ => {
          res.status(429).send('Too Many Requests');
      });
   };

app.use(rateLimiterMiddleware);
```
[More details on in-memory Block Strategy here](https://github.com/animir/node-rate-limiter-flexible/wiki/In-memory-Block-Strategy)

## Setup Insurance Strategy for store limiters

There may be many reasons to take care of cases when limits store like Redis is down:
1. you have just started your project and do not want to spend time on setting up Redis Cluster or any other stable infrastructure just to handle limits more stable.
2. you do not want to spend more money on setting up 2 or more instances of database.
3. you need to limit access to an application and you want just sleep well over weekend.

This example demonstrates memory limiter as insurance. Yes, it would work wrong if redis is down and redis limiter has 300 points for all NodeJS processes and then it works in memory with the same 300 points per process not overall. We can level that.

```
const express = require('express');
const Redis = require('ioredis');
const redisClient = new Redis({ enableOfflineQueue: false });

const app = express();

const rateLimiterMemory = new RateLimiterMemory({
  points: 60, // 300 / 5 if there are 5 processes at all
  duration: 60,
});

const rateLimiterRedis = new RateLimiterRedis({
  storeClient: redisClient,
  points: 300, // Number of points
  duration: 60, // Per 60 seconds,
  inmemoryBlockOnConsumed: 301, // If userId or IP consume >=450 points per minute
  inmemoryBlockDuration: 60, // Block it for a minute in memory, so no requests go to Redis
  insuranceLimiter: rateLimiterMemory,
});

// req.userId should be set by someAuthMiddleware. It is up to you, how to do that
app.use(someAuthMiddleware);

const rateLimiterMiddleware = (req, res, next) => {
   // req.userId should be set
   const key = req.userId ? req.userId : req.connection.remoteAddress;
   const pointsToConsume = req.userId ? 1 : 30;
   rateLimiterRedis.consume(key, pointsToConsume)
      .then(() => {
          next();
      })
      .catch(_ => {
          res.status(429).send('Too Many Requests');
      });
   };

app.use(rateLimiterMiddleware);
```

Added insurance `rateLimiterMemory` is used only when Redis can not process request by some reason. Any limiter from this package can be used as insurance limiter. You can have another Redis up and running for a case if the first is down as well.

[More details on Insurance Strategy here](https://github.com/animir/node-rate-limiter-flexible/wiki/Insurance-Strategy)