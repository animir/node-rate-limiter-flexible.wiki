# RateLimiterSQLite

It supports `sqlite3`, `better-sqlite3` and `knex`. Set [storeType](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#storetype) option to make it work with `better-sqlite3` or `knex`.

```js
const sqlite3 = require('sqlite3').verbose();
const { RateLimiterSQLite } = require('rate-limiter-flexible');

const db = new sqlite3.Database('./rate_limiter.sqlite')
const opts = {
  storeClient: db,
  tableName: 'rate_limiter_flexible',
  points: 5, // Number of points
  duration: 1, // Per second(s)
};

const rateLimiter = new RateLimiterSQLite(opts)
rateLimiter.consume(userEmail, 2)
  .then((rateLimiterRes) => {
    // 2 points consumed
  })
  .catch((rej) => {
    // there are no more points to consume
  });

```

Check [rateLimiterRes](https://github.com/animir/node-rate-limiter-flexible?tab=readme-ov-file#ratelimiterres-object) object description.

### Async SQLite table creation

SQLite requires a rate limiter table be created before the limiter instance can be used.
You can provide a callback as the second constructor parameter when creating a new instance: `new RateLimiterMySQL(opts, ready)`. Once the table is created the `ready` callback will be called.

Alternatively, you can create a table for rate limiter before limiter initialization, then set `tableCreated` rate limiter option to `true`.