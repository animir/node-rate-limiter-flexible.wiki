# RateLimiterSQLite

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

```

### Async SQLite table creation

SQLite connections typically take milliseconds to establish. Any rate limiter method calls will be rejected with an Error during this connection period until the connection is fully established.
You can provide a callback as the second constructor parameter when creating a new instance: `new RateLimiterMySQL(opts, ready)`. Once the table is created the `ready` callback will be called. Alternatively, you can create a table for rate limiter before limiter initialization, then set `tableCreated` rate limiter option to `true`.