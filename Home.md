Welcome to the rate-limiter-flexible wiki!

Promisified rate limiter, brute-force and DoS protection suitable for distributed high traffic node.js applications.

Read about Flexible Fixed Window rate limiting algorithm [here](https://github.com/animir/node-rate-limiter-flexible/wiki/Fixed-Window-rate-limiting-algorithm-explained).

**Get started**
* [Options list](https://github.com/animir/node-rate-limiter-flexible/wiki/Options)
* [API methods](https://github.com/animir/node-rate-limiter-flexible/wiki/API-methods)

**Middlewares and plugins**
* [Express middleware](https://github.com/animir/node-rate-limiter-flexible/wiki/Express-Middleware)
* [Koa middleware](https://github.com/animir/node-rate-limiter-flexible/wiki/Koa-Middleware)
* [Hapi plugin](https://github.com/animir/node-rate-limiter-flexible/wiki/Hapi-plugin)

**Migration from other packages**
* [ExpressBrute](https://github.com/animir/node-rate-limiter-flexible/wiki/ExpressBrute-migration)
* [limiter](https://github.com/animir/node-rate-limiter-flexible/wiki/RateLimiterQueue#migration-from-limiter)

**Limiters:**
* [Cluster](https://github.com/animir/node-rate-limiter-flexible/wiki/Cluster)
* [Drizzle](https://github.com/animir/node-rate-limiter-flexible/wiki/Drizzle) 
* [DynamoDB](https://github.com/animir/node-rate-limiter-flexible/wiki/DynamoDB)
* [Etcd](https://github.com/animir/node-rate-limiter-flexible/wiki/Etcd)
* [Memcached](https://github.com/animir/node-rate-limiter-flexible/wiki/Memcache)
* [Memory](https://github.com/animir/node-rate-limiter-flexible/wiki/Memory)
* [MongoDB](https://github.com/animir/node-rate-limiter-flexible/wiki/Mongo) (with [sharding support](https://github.com/animir/node-rate-limiter-flexible/wiki/Mongo#mongodb-sharding-options))
* [MySQL](https://github.com/animir/node-rate-limiter-flexible/wiki/MySQL)
* [PM2 Cluster](https://github.com/animir/node-rate-limiter-flexible/wiki/PM2-cluster)
* [PostgreSQL](https://github.com/animir/node-rate-limiter-flexible/wiki/PostgreSQL)
* [Prisma](https://github.com/animir/node-rate-limiter-flexible/wiki/Prisma)
* [Redis](https://github.com/animir/node-rate-limiter-flexible/wiki/Redis)
* [SQLite](https://github.com/animir/node-rate-limiter-flexible/wiki/SQLite)
* [Upstash Redis](https://github.com/animir/node-rate-limiter-flexible/wiki/RateLimiterUpstash)
* Valkey: [iovalkey](https://github.com/animir/node-rate-limiter-flexible/wiki/IoValkey) and [Valkey Glide](https://github.com/animir/node-rate-limiter-flexible/wiki/Valkey-Glide)
* [BurstyRateLimiter](https://github.com/animir/node-rate-limiter-flexible/wiki/BurstyRateLimiter)
* [RateLimiterUnion](https://github.com/animir/node-rate-limiter-flexible/wiki/RateLimiterUnion)
* [RateLimiterQueue](https://github.com/animir/node-rate-limiter-flexible/wiki/RateLimiterQueue)

**Wrappers:**
* [AWS SDK v3 Client Rate Limiter](https://github.com/animir/node-rate-limiter-flexible/wiki/AWS-SDK-v3-Client-Rate-Limiter) Prevent punishing rate limit.
* [RLWrapperBlackAndWhite](https://github.com/animir/node-rate-limiter-flexible/wiki/Black-and-White-lists) Black and White lists
* [RLWrapperTimeouts](https://github.com/animir/node-rate-limiter-flexible/wiki/RLWrapperTimeouts) Custom timeouts

**Knowledge base:**
* [In-memory Block Strategy](https://github.com/animir/node-rate-limiter-flexible/wiki/In-memory-Block-Strategy)
* [Insurance Strategy](https://github.com/animir/node-rate-limiter-flexible/wiki/Insurance-Strategy)
* [Periodic sync to reduce number of requests](https://github.com/animir/node-rate-limiter-flexible/wiki/Consume-with-periodic-sync-to-reduce-number-of-requests)
* [Usage example](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example)
  * [Minimal protection against password brute-force](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#minimal-protection-against-password-brute-force)
  * [Login endpoint protection](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#login-endpoint-protection)
  * [Websocket connection prevent flooding](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#websocket-single-connection-prevent-flooding)
  * [Dynamic block duration](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#dynamic-block-duration)
  * [Different limits for authorized users](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#authorized-and-not-authorized-users)
  * [Different limits for different parts of application](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#different-limits-for-different-parts-of-application)
  * [Block Strategy in memory against massive DDoS](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#apply-in-memory-block-strategy-against-massive-ddos)
  * [Insurance Strategy](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#apply-in-memory-block-strategy-for-better-protection)
  * [Third-party API, crawler, bot rate limiting](https://github.com/animir/node-rate-limiter-flexible/wiki/Overall-example#third-party-api-crawler-bot-rate-limiting)