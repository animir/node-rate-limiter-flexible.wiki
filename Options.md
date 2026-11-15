You can change any option in runtime, e.g. `rateLimiter.points = 50` will change number of allowed points. `rateLimiter.duration = 5` won't change already created keys, but it will affect all new keys.

* [points](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#points)
* [duration](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#duration)
* [keyPrefix](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#keyprefix)
* [blockDuration](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#blockduration)
* [blockOnConsumed](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#blockonconsumed)
* [storeClient](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#storeclient)
* [inMemoryBlockOnConsumed](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#inmemoryblockonconsumed)
* [inMemoryBlockDuration](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#inmemoryblockduration)
* [insuranceLimiter](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#insurancelimiter)
* [storeType](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#storetype)
* [dbName](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#dbname)
* [tableName](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#tablename)
* [tableCreated](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#tablecreated)
* [clearExpiredByTimeout](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#clearexpiredbytimeout)
* [execEvenly](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#execevenly)
* [execEvenlyMinDelayMs](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#execevenlymindelayms)

Specific:

Mongo
* [indexKeyPrefix](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#indexkeyprefix)
* [disableIndexesCreation](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#disableindexescreation)

Nodejs Cluster
* [timeoutMs](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#timeoutms)

Redis
* [customIncrTtlLuaScript](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#customincrttlluascript)
* [rejectIfRedisNotReady](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#rejectifredisnotready)
* [useRedisPackage](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#useredispackage)
* [useRedis3AndLowerPackage](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#useredis3andlowerpackage)

PostgreSQL
* [schemaName](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#schemaname)

DynamoDB
* [dynamoTableOpts](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#dynamotableopts)
* [ttlSet](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#ttlset)

Drizzle
* [schema](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#schema)

# Options

* #### keyPrefix
    `Default: 'rlflx'` 

    It is required when you need to create two or more limiters with different options so keys don't interfere with different limiters.
    
    Set to empty string `''`, if keys should be stored without prefix. 

    Note: for some limiters it should correspond to Storage requirements for tables or collections name,
     as `keyPrefix` may be used as their name.

* #### points
    `Required`. Must be number.

    Maximum number of points can be consumed over duration. Limiter compares this number with number of consumed points by key to reject or resolve an action.
    
    `points` value can be updated anytime, e.g. `rateLimiter.points = 3`. Take a look at [this test case](https://github.com/animir/node-rate-limiter-flexible/blob/master/test/RateLimiterRedis.redis.test.js#L61).

* #### duration
    `Required`. Must be non-negative number >= 0.

    Number of seconds before consumed points are reset, starting from the time of the first consumed point on a key. Points will be reset every second if the duration is set to 1 second.

    Points never expire, if `duration` is 0.

    Use whole seconds. Redis, Valkey, Valkey Glide and Memcached round values between 0 and 1 up to 1 second, and round fractional values above 1 down (1.5 works as 1).

    Memory, Cluster, MongoDB, SQL, DynamoDB and Etcd keep fractional values as set. To get the same behaviour on every store, avoid fractions.

* #### blockDuration
    `Default: 0`

    If blockDuration is a positive number and more points are consumed than available, the limiter prolongs points lifetime for `blockDuration` seconds. It rejects further consume calls for that key during this blockDuration time.

    Use whole seconds. Redis, Valkey, Valkey Glide and Memcached round values between 0 and 1 up to 1 second, and round fractional values above 1 down (1.5 works as 1). Memory, Cluster, MongoDB, SQL, DynamoDB and Etcd keep fractional values as set. To get the same behaviour on every store, avoid fractions.

    This feature can be used to stop malicious activities for an extended period.

    For store limiters, set [blockOnConsumed](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#blockonconsumed) to start the block later than right after `points` are exceeded.

* #### blockOnConsumed
    `Default: 0`

    For store limiters like Redis or Valkey. Set number of consumed points at which a key is blocked in storage for `blockDuration` seconds. It works only if `blockDuration` is a positive number. Must be equal to or greater than `points`, otherwise the limiter throws an error.

    By default, a key is blocked as soon as more than `points` are consumed. With `blockOnConsumed`, actions over `points` are rejected, but the counter in storage keeps increasing. The block is set once, when consumed points reach `blockOnConsumed`. Later consume calls don't extend it.

    It is useful when several processes or servers share one store: all of them increment the same counter, and the block in storage applies to all of them. Combine it with `inMemoryBlockOnConsumed` and `inMemoryBlockDuration` to stop sending requests to the store once a key is blocked.

    ```javascript
    const rateLimiter = new RateLimiterRedis({
      storeClient: redisClient,
      points: 10,
      duration: 10,
      blockDuration: 60,
      blockOnConsumed: 15,
      inMemoryBlockOnConsumed: 15,
      inMemoryBlockDuration: 30,
    });
    ```

    | Consume call | Result |
    |---|---|
    | 1-10 | resolved |
    | 11-14 | rejected, no block, counter keeps increasing in storage |
    | 15 | rejected, key is blocked in storage for 60 seconds and in current process memory for 30 seconds |
    | 16+ | rejected, block is not extended |


    Notes:
    * `0` or a value equal to `points` works the same as the default behaviour.
    * The value is converted to an integer, e.g. `15.9` becomes `15`.
    * If `inMemoryBlockOnConsumed` is less than `blockOnConsumed`, the in-memory block stops requests before they reach the store. The counter in storage may never reach `blockOnConsumed`, so the block in storage is not set by this process.
    * If `inMemoryBlockOnConsumed` is set without `inMemoryBlockDuration` and it is less than or equal to `blockOnConsumed`, the block in storage is not set at all.
    * `insuranceLimiter` doesn't get `blockOnConsumed` by default. While the store is unavailable, the insurance limiter blocks as soon as `points` are exceeded.

* #### storeClient
    `Required for Redis, Memcached, MongoDB, MySQL, PostgreSQL, etc` 

    Have to be `redis`, `ioredis`, `memcached`, `mongodb`, `pg`, `mysql2`, `mysql` or any other related pool or connection.

* #### inMemoryBlockOnConsumed
    `Default: 0`

    For Redis, Memcached, MongoDB, MySQL, PostgreSQL, etc.

    Enable it against DoS attacks. In-memory blocking works in **current process memory** and for `consume` method only.

    It blocks a key in memory for [msBeforeNext](https://github.com/animir/node-rate-limiter-flexible#ratelimiterres-object) milliseconds from the last consume result, if `inMemoryBlockDuration` is not set. This helps to avoid extra requests. `inMemoryBlockOnConsumed` value is supposed to be equal or more than `points` option. Sometimes it is not necessary to increment counter on store, if all points are consumed already.

* #### inMemoryBlockDuration
    `Default: 0`

    Block key for `inMemoryBlockDuration` seconds, if `inMemoryBlockOnConsumed` or more points are consumed. Set it the same as `blockDuration` option for distributed application to have consistent result on all processes.

    Note: if `inMemoryBlockDuration` is not set and `inMemoryBlockOnConsumed` is reached before a key is blocked in storage, the block in storage by `blockDuration` is not set. For example, `points: 10`, `blockDuration: 60` and `inMemoryBlockOnConsumed: 10` or `11`.

* #### insuranceLimiter
    `Default: undefined` 

    Instance of RateLimiterAbstract extended object to store limits, 
when database comes up with any error. 

    All data from `insuranceLimiter` is NOT copied to parent limiter, when error gone

    **Note:** `insuranceLimiter` automatically setup `blockDuration` and `execEvenly` 
to same values as in parent to avoid unexpected behaviour

## Specific options

* #### storeType
    For MySQL and PostgreSQL it is required only for Knex and have to be set to 'knex'.
    
    For SQLite limiter it should be set if you use 'better-sqlite3' or 'knex' packages, defaulting to 'sqlite3'.


* #### dbName
    `Default for MySQL: 'rtlmtrflx'`

    `Default for MongoDB: 'node-rate-limiter-flexible'`

    Database where limits are stored. It is created during creating a limiter.
    Doesn't work with Mongoose, as mongoose connection is established to exact database.

* #### tableName
    `Default: equals to 'keyPrefix' option`
    
    For MongoDB, MySQL, PostgreSQL, SQLite. 

    By default, limiter creates a table for each unique `keyPrefix`. 
`tableName` option sets table/collection name where values should be stored.

* #### tableCreated
    `Default: false`
    For MySQL, PostgreSQL, SQLite, and DynamoDB.

    Do not create a table for rate limiter, if `tableCreated=true`. `ready` callback in construct can be safely omitted if table already created.

* #### clearExpiredByTimeout
    `Default: true`
    For MySQL, SQLite, and PostgreSQL.

    Rate limiter deletes data expired more than 1 hour ago every 5 minutes.

    Note, call `rateLimiter.clearExpired(Date.now() - 3600000)` manually to remove expired rows in AWS Lambda or GCP function.

* #### execEvenly
    `Default: false` 

    Delay action to be executed evenly over duration.
    First action in duration is executed without delay.
    All next allowed actions in current duration are delayed by formula `msBeforeDurationEnd / (remainingPoints + 2)` 
    with minimum delay of `duration * 1000 / points`.
    It allows to cut off load peaks similar way to Leaky Bucket.
    Read about it more in [this article](https://github.com/animir/node-rate-limiter-flexible/wiki/Smooth-out-traffic-peaks).

    Note: it isn't recommended to use it for long duration and few points, 
    as it may delay action for too long with default `execEvenlyMinDelayMs`.

* #### execEvenlyMinDelayMs
    `Default: duration * 1000 / points`

    Sets minimum delay in milliseconds, when action is delayed with `execEvenly`  

### Options specific to Mongo

* #### indexKeyPrefix
    `Default: {}`

    Object which is used to create combined index by `{...indexKeyPrefix, key: 1}` attributes.

* #### disableIndexesCreation
    `Default: false`

    Disable indexes creation that are created by default on limiter creation. Call async `createIndexes` manually. Note, without indexes no limiter would work properly.

    ```js
    const limiter = new RateLimiterMongo({
        storeClient: mongoClient,
        points: 10,
        duration: 1,
        disableIndexesCreation: true
    });
    await limiter.createIndexes();
    ```

### Options specific to Cluster

* #### timeoutMs
    `Default: 5000` 

    Timeout for communication between worker and master over IPC. 
    If master doesn't response in time, promise is rejected with Error

### Redis specific options

* #### rejectIfRedisNotReady
    `Default: false` 

    If set to `true` RateLimiterRedis rejects requests immediately when Redis client status is not `ready`. Useful for high traffic applications or / and in combination with [insuranceLimiter](https://github.com/animir/node-rate-limiter-flexible/wiki/Options#insurancelimiter).

* #### customIncrTtlLuaScript
    Use custom Lua script to make increments.
    See this [rejected when consume more than maximum points and multiply delay](https://github.com/animir/node-rate-limiter-flexible/blob/master/test/RateLimiterRedis.ioredis.test.js#L62) test for example.

* #### useRedisPackage
    By default it identifies `redis` package correctly, but they changed so much, so you can set `useRedisPackage` option to `true` explicitly if this doesn't work out of the box.
    If set to `true` `storeClient` should be created with `redis` package of version 4+.

* #### useRedis3AndLowerPackage
    `Default: false`
    `Danger!` It isn't fully supported. Test it carefully or just upgrade your `redis` package to version 4 or later.
    If set to `true` `storeClient` should be created with `redis` package of version 3 or lower.

### PostgreSQL options
* #### schemaName
    By default it connects to `public` or your default schema. Use `schemaName` option to store data in different schema.

### DynamoDB options
* #### dynamoTableOpts
    By default it is set to:
    ```javascript
    {
        readCapacityUnits: 25,
        writeCapacityUnits: 25,
    }
    ```

* #### ttlSet
    `Default: false` 
    
    By default RateLimiterDynamo requests DynamoDB to check TTL settings. You can set `ttlSet` option to `true` to skip TTL requests during limiter instantiation. This could be useful in a serverless environment.

### Drizzle options
* #### schema
    Required.

    Example:

```javascript
const rateLimiterFlexible = pgTable('RateLimiterFlexible', {
  key: text('key').primaryKey(),
  points: integer('points').notNull(),
  expire: timestamp('expire'),
})
```    