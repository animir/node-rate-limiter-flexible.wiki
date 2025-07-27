# RateLimiterDrizzle

It was tested with PostgreSQL.

## Usage

1. Create schema.js
```javascript
// schema.js
const {pgTable, text, integer, timestamp} = require("drizzle-orm/pg-core")

export const rateLimiterFlexibleSchema = pgTable('RateLimiterFlexible', {
  key: text('key').primaryKey(),
  points: integer('points').notNull(),
  expire: timestamp('expire'),
})
```

2. Create drizzle.config.js
```javascript
// drizzle.config.js
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  out: './drizzle',
  schema: './schema.js',
  dialect:"postgresql",
  dbCredentials: {
    url:"postgres://root:secret@127.0.0.1:5432",
  },
})
```

3. Run `npx drizzle-kit push`.

4. Use this code in your app.

```javascript
const { drizzle } = require("drizzle-orm/node-postgres")
const { RateLimiterDrizzle } = require('rate-limiter-flexible')
const { pgTable, text, integer, timestamp } = require('drizzle-orm/pg-core')

const rateLimiterFlexibleSchema = pgTable('RateLimiterFlexible', {
  key: text('key').primaryKey(),
  points: integer('points').notNull(),
  expire: timestamp('expire'),
})

const db = drizzle("postgres://root:secret@127.0.0.1:5432")

const rateLimiter = new RateLimiterDrizzle({
  storeClient: db,
  schema: rateLimiterFlexibleSchema,
  points: 3, // Number of points
  duration: 1, // Per second
})

async function rateLimit(userId) {
  try {
    const rlRes = await rateLimiter.consume(userId, 1) // consume 1 point
    console.log(rlRes)
      // {
      //   remainingPoints: 2,
      //   msBeforeNext: 976,
      //   consumedPoints: 1,
      //   isFirstInDuration: true
      // }
  } catch (rejRes) {
    if (rejRes instanceof Error) {
      // Some error
      // It never happens if `insuranceLimiter` is configured
    } else {
      // If there is no error, rejRes promise is rejected with number of ms before next request allowed
      //
      // For example, in express.js you could set headers and send 429
      // const secs = Math.round(rejRes.msBeforeNext / 1000) || 1;
      // res.set('Retry-After', String(secs));
      // res.status(429).send('Too Many Requests');
    }

    throw rejRes
  }
}

```

Instead of userId any identifier like email or IP address can be used.