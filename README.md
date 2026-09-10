# My Redis Backpack:

### What is redis ?

- Redis is a high performance _in memory data store_ Which is commonly use as
  _cache_, _database_ and _message broker_
- The actually stand for `REmote DIctionary Server`.
- Redis store most of it's data in RAM.

## Redis Backup:

- There are two types of redis backup `RDB (Redis Database backup)` or
  `AOF (Append only File)`

## RDB (Redis Database Backup)

- **RDB = Redis Database Backup**
- RDB is a **snapshot-based persistence system**.
- After a specific interval, Redis takes a **snapshot of the full dataset**.
- The snapshot is stored on **Disk** as a `dump.rdb` file.
- If the Redis server restarts, Redis can **restore the data from `dump.rdb`
  back into RAM**.
- If the server crashes, Redis can restore data from the **last available
  snapshot**.
- RDB does **not save every command immediately**; it saves data periodically as
  snapshots.
- Because it does not write every operation to disk, RDB generally has **low
  performance overhead**.
- The main disadvantage is that **data written after the last snapshot may be
  lost** if the server crashes.

### Example:

```js
SET name "Mostafiz"
SET age 20
SET hobby "coding"

// Let's say RDB takes a snapshot after 5 seconds.
```

Suppose Redis has:

```text
RAM
│
├── name  → Mostafiz
├── age   → 20
└── hobby → coding
```

After 5 seconds:

```text
RAM
  ↓
RDB Snapshot
  ↓
dump.rdb (Disk)
```

Now, if the server crashes after the snapshot:

```text
Redis Server Crash ❌
        ↓
Server Restart
        ↓
Read dump.rdb
        ↓
Restore data into RAM
```

### Important Point

If new data is added **after the last snapshot**:

```js
SET name "Mostafiz"
SET age 20

// RDB Snapshot ✅

SET hobby "coding"

// Server Crash ❌
```

The `hobby` data **may be lost**, because it was added after the last snapshot.

### In One Line

> **RDB periodically takes a snapshot of the Redis dataset and saves it to disk
> so that Redis can restore the data after a restart or crash.**

## AOF (Append Only File)

- **AOF = Append Only File**
- AOF is a **persistence mechanism** in Redis.
- AOF **records every write operation** performed on Redis.
- These operations are stored in an **AOF file on Disk**.
- If the Redis server restarts, Redis can **replay the recorded commands** from
  the AOF file to restore the data into RAM.
- Unlike RDB, AOF does **not depend only on periodic snapshots**.
- AOF provides **better data durability** than RDB because write operations can
  be persisted more frequently.
- AOF file can become **larger than an RDB file** because it stores write
  operations.
- AOF can be configured with different `appendfsync` options to control how
  frequently data is synchronized to disk.

### Example:

```js
SET name "Mostafiz"
SET age 20
SET hobby "coding"
```

AOF records these write operations:

```text
SET name "Mostafiz"
SET age 20
SET hobby "coding"
```

Conceptually:

```text
Redis RAM
    │
    │ Write Operations
    ↓
AOF
    │
    ↓
Disk
```

### If Server Crashes

Suppose Redis received:

```js
SET name "Mostafiz"
SET age 20
SET hobby "coding"
```

And these commands were persisted in AOF.

Then:

```text
Redis Server Crash ❌
        ↓
Server Restart
        ↓
Read AOF file
        ↓
Replay commands
        ↓
SET name "Mostafiz"
SET age 20
SET hobby "coding"
        ↓
Restore data into RAM
```

### RDB vs AOF

```text
RDB:
RAM → Periodic Snapshot → dump.rdb → Disk

AOF:
RAM → Write Operations → appendonly.aof → Disk
```

### Important Point

RDB-এর ক্ষেত্রে:

```text
Snapshot → Data
```

AOF-এর ক্ষেত্রে:

```text
Commands → Data
```

### `appendfsync`

AOF-এ `appendfsync` দিয়ে ঠিক করা যায় **কত ঘন ঘন Redis AOF data disk-এ sync
করবে**।

#### 1. `always`

```text
Every Write
     ↓
Disk Sync
```

- সবচেয়ে বেশি durability
- কিন্তু performance কম হতে পারে

#### 2. `everysec`

```text
Writes
  ↓
~Every 1 Second
  ↓
Disk Sync
```

- Performance এবং durability-এর মধ্যে ভালো balance
- সাধারণত খুব common option

#### 3. `no`

```text
Redis
  ↓
Operating System decides when to sync
```

- Redis নিজে disk sync control করে না

### In One Line

> **AOF records Redis write operations in a file so that the commands can be
> replayed to rebuild the dataset after a restart or crash.**

## Redis data type:

- String
- List
- Hashes
- Set
- Sorted Set (ZSet)
- Bitmaps
- Stream
- HyperLogLog
- Geo Spatial Indexes

## Redis Server:

- Store data into RAM
- Manage Data
- Running on port: 6379
- The main redis process

## Redis Client:

- Redis Client is a tool or Application, Which helps to communicate with
  `Redis Server`.

   ### 3 Types of Redis Client:

                                                                  #### Programming Language Library:
                                                                              - redis-py  (Python)
                                                                              - node-redis, ioredis (Javascript/ Node Js)
                                                                              - Jedis, lettuce (Java)
                                                                              - Predis (PHP)

                                                                  #### GUI Client : Redis Insight
                                                                  #### CLI Client: redis-cli

## Redis Cli:

- This is a build in terminal or command line tool of redis.

## Redis Server Vs Redis Client

| Redis Server             | Redis Client               |
| ------------------------ | -------------------------- |
| আসল Redis process        | Server-এর সাথে যোগাযোগ করে |
| Data manage করে          | Command পাঠায়              |
| RAM-এ data রাখে          | Data request করে           |
| Port `6379`-এ listen করে | Server-এর সাথে connect করে |
| `redis-server`           | `redis-cli`                |

# Redis String Commands

## 1. `SET`

To set a value.

```cmd
SET key value
```

Example:

```cmd
SET name fahim
```

---

## 2. `SETEX`

To set a key and value with an expiration time in seconds.

```cmd
SETEX key expire value
```

Example:

```cmd
SETEX session 3600 abc123
```

The key will expire after `3600` seconds.

---

## 3. `GET`

To get a value by key.

- Returns `nil` if the key does not exist.
- Returns the value if the key exists.

```cmd
GET key
```

Example:

```cmd
GET name
```

---

## 4. `GETRANGE`

To get a specific range of characters from a string.

```cmd
GETRANGE key startIndex endIndex
```

Example:

```cmd
SET name fahim
GETRANGE name 0 2
```

Result:

```text
fah
```

---

## 5. `STRLEN`

To get the length of a string value.

```cmd
STRLEN key
```

Example:

```cmd
SET name fahim
STRLEN name
```

Result:

```text
5
```

---

## 6. `EXPIRE`

To set an expiration time for an existing key.

The expiration time is specified in seconds.

```cmd
EXPIRE key seconds
```

Example:

```cmd
EXPIRE name 60
```

The `name` key will expire after 60 seconds.

---

## 7. `TTL`

To check the remaining expiration time of a key.

```cmd
TTL key
```

Possible results:

- Positive number → remaining TTL in seconds
- `-1` → key exists but has no expiration
- `-2` → key does not exist / has expired

Example:

```cmd
TTL name
```

---

## 8. `RENAME`

To rename an existing key.

```cmd
RENAME oldKey newKey
```

Example:

```cmd
SET name fahim

RENAME name firstName
```

Now:

```cmd
GET firstName
```

will return:

```text
fahim
```

---

## 9. `MSET`

To set multiple keys and values at once.

```cmd
MSET key value key value key value ...
```

Example:

```cmd
MSET name fahim age 20 isStudent yes
```

This creates:

```text
name       → fahim
age        → 20
isStudent  → yes
```

---

## 10. `MGET`

To get multiple keys at once.

```cmd
MGET key key key
```

Example:

```cmd
MGET name age isStudent
```

Result:

```text
fahim
20
yes
```

---

# Numeric String Commands

Redis String values can also be used as numbers for increment/decrement
operations.

## 11. `INCR`

To increment a numeric value by `1`.

```cmd
INCR key
```

Example:

```cmd
SET age 20

INCR age
```

Result:

```text
21
```

---

## 12. `DECR`

To decrement a numeric value by `1`.

```cmd
DECR key
```

Example:

```cmd
SET age 20

DECR age
```

Result:

```text
19
```

---

## 13. `INCRBY`

To increment a numeric value by a specific amount.

```cmd
INCRBY key value
```

Example:

```cmd
SET age 20

INCRBY age 20
```

Result:

```text
40
```

---

## 14. `DECRBY`

To decrement a numeric value by a specific amount.

```cmd
DECRBY key value
```

Example:

```cmd
SET age 40

DECRBY age 20
```

Result:

```text
20
```

---

## 15. `INCRBYFLOAT`

To increment a numeric value by a floating-point number.

```cmd
INCRBYFLOAT key value
```

Example:

```cmd
SET age 20

INCRBYFLOAT age 20.4
```

Result:

```text
40.4
```

---

# Learning Curve

```text
Redis
│
└── String
    │
    ├── SET
    ├── GET
    ├── SETEX
    ├── GETRANGE
    ├── STRLEN
    │
    ├── MSET
    ├── MGET
    │
    ├── INCR
    ├── INCRBY
    ├── INCRBYFLOAT
    │
    ├── DECR
    ├── DECRBY
    │
    ├── EXPIRE
    ├── TTL
    │
    └── RENAME
```

# Redis Global Commands

Global commands are commands that work with Redis keys across the database.

---

## 1. `KEYS pattern`

**Find keys that match a specific pattern.**

```bash
KEYS pattern
```

Examples:

```bash
KEYS *
```

→ Get **all keys**.

```bash
KEYS user:*
```

→ Get all keys starting with `user:`.

```bash
KEYS *name
```

→ Get all keys ending with `name`.

```bash
KEYS *user*
```

→ Get all keys containing `user`.

### Common patterns

```text
*       → zero or more characters
?       → exactly one character
[abc]   → one character: a, b, or c
[a-z]   → one character from a to z
```

> ⚠️ **Production:** Avoid `KEYS *` on large databases because it can block
> Redis. Prefer `SCAN`.

---

## 2. `FLUSHALL`

**Delete ALL keys from ALL Redis databases.**

```bash
FLUSHALL
```

Example:

```text
Before:

user:1
user:2
product:1
session:123
```

Run:

```bash
FLUSHALL
```

After:

```text
(empty)
```

> ⚠️ **Dangerous command:** `FLUSHALL` permanently removes all keys from the
> Redis server. Use carefully, especially in production.

---

# Quick Revision

| Command        | Purpose                            |
| -------------- | ---------------------------------- |
| `KEYS pattern` | Find keys matching a pattern       |
| `KEYS *`       | Get all keys                       |
| `FLUSHALL`     | Delete all keys from all databases |
| `SCAN`         | Safely iterate through keys        |

## Easy Memory Trick

```text
KEYS     → Find keys
FLUSHALL → Delete everything
SCAN     → Safely scan keys
```

## List Command:

# Redis List Commands

Redis **List** is an ordered collection of strings where elements are stored by
index.

```text
Index:   0        1        2
        ┌────────┬────────┬────────┐
List:   │ movie1 │ movie2 │ movie3 │
        └────────┴────────┴────────┘
         ↑                 ↑
       LEFT              RIGHT
```

---

## 1. `LPUSH`

**Add one or multiple elements from the LEFT side of the list.**

```bash
LPUSH key value [value ...]
```

Example:

```bash
LPUSH movies "Avatar" "Titanic" "Pushpa"
```

Result:

```text
Pushpa → Titanic → Avatar
```

> **Remember:** `LPUSH` adds elements to the **left/top** of the list.

---

## 2. `RPUSH`

**Add one or multiple elements from the RIGHT side of the list.**

```bash
RPUSH key value [value ...]
```

Example:

```bash
RPUSH movies "Avatar" "Titanic" "Pushpa"
```

Result:

```text
Avatar → Titanic → Pushpa
```

> **Remember:** `RPUSH` adds elements to the **right/bottom** of the list.

---

## 3. `LRANGE`

**Get a range of elements from a list.**

```bash
LRANGE key start stop
```

Example:

```bash
LRANGE movies 0 -1
```

`0` = first element `-1` = last element

So:

```bash
LRANGE movies 0 -1
```

returns **all elements**.

### Get specific range

```bash
LRANGE movies 1 3
```

Returns elements from index `1` through index `3`.

> **Important:** `stop` index is **inclusive**.

---

## 4. `LINDEX`

**Get an element from a specific index.**

```bash
LINDEX key index
```

Example:

```bash
LINDEX movies 2
```

Returns the value at index `2`.

```text
Index:   0       1       2
        movie1  movie2  movie3
                         ↑
                      LINDEX 2
```

---

## 5. `LSET`

**Update/change the value at a specific index.**

```bash
LSET key index value
```

Example:

```bash
LSET movies 1 "Inception"
```

Before:

```text
movie1 → movie2 → movie3
```

After:

```text
movie1 → Inception → movie3
```

---

## 6. `LPOP`

**Remove and return elements from the LEFT side.**

```bash
LPOP key [count]
```

Example:

```bash
LPOP movies
```

Removes **one** element.

To remove multiple elements:

```bash
LPOP movies 3
```

Removes up to **3 elements from the left**.

---

## 7. `RPOP`

**Remove and return elements from the RIGHT side.**

```bash
RPOP key [count]
```

Example:

```bash
RPOP movies
```

Removes one element from the right.

Multiple elements:

```bash
RPOP movies 3
```

Removes up to 3 elements from the right.

---

## 8. `SORT` — Ascending

Sort list elements in ascending order.

```bash
SORT country ALPHA ASC
```

Example:

```text
Bangladesh
Canada
India
USA
```

> `ALPHA` is used when sorting **strings alphabetically**.

---

## 9. `SORT` — Descending

Sort list elements in descending alphabetical order.

```bash
SORT country ALPHA DESC
```

Example:

```text
USA
India
Canada
Bangladesh
```

---

## 10. `LLEN`

**Get the number of elements in a list.**

```bash
LLEN key
```

Example:

```bash
LLEN movies
```

If the list contains:

```text
Avatar → Titanic → Pushpa
```

Result:

```text
3
```

---

## 11. `LPUSHX`

**Push elements to the LEFT only if the key already exists.**

```bash
LPUSHX key value [value ...]
```

Example:

```bash
LPUSHX movies "Avatar"
```

### Important

If `movies` does not exist:

```text
Nothing happens.
```

If `movies` already exists:

```text
Avatar
↓
Existing list
```

> `X` → **only if the key exists**

---

## 12. `RPUSHX`

**Push elements to the RIGHT only if the key already exists.**

```bash
RPUSHX key value [value ...]
```

If the key doesn't exist:

```text
Nothing happens.
```

If the key exists:

```text
Existing list → new value
```

---

## 13. `LINSERT`

**Insert a new element before or after a specific pivot value.**

```bash
LINSERT key BEFORE|AFTER pivot element
```

Example:

```bash
LINSERT movies BEFORE "Avatar" "Inception"
```

Before:

```text
Titanic → Avatar → Pushpa
```

After:

```text
Titanic → Inception → Avatar → Pushpa
```

### What is `pivot`?

The **pivot** is the existing element that Redis uses as the reference point.

```text
        pivot
          ↓
Titanic → Avatar → Pushpa
```

`BEFORE`:

```text
Titanic → New → Avatar → Pushpa
```

`AFTER`:

```text
Titanic → Avatar → New → Pushpa
```

---

## 14. `BLPOP`

**Blocking Left POP**

```bash
BLPOP key timeout
```

Removes and returns an element from the **LEFT side**.

Example:

```bash
BLPOP movies 60
```

If `movies` has an element:

```text
movies
↓
Pushpa → Avatar → Titanic
```

Redis immediately returns:

```text
1) "movies"
2) "Pushpa"
```

And `Pushpa` is removed.

### If the list is empty

Redis waits for up to `60` seconds.

```bash
BLPOP movies 60
```

If another client adds an item during that time:

```bash
LPUSH movies "Inception"
```

`BLPOP` can immediately receive it.

> `B` = **Blocking**

---

## 15. `BRPOP`

**Blocking Right POP**

```bash
BRPOP key timeout
```

Removes and returns an element from the **RIGHT side**.

Example:

```bash
BRPOP movies 60
```

If:

```text
Pushpa → Avatar → Titanic
```

Redis returns:

```text
Titanic
```

and removes it.

If the list is empty, Redis waits for the specified timeout.

---

# Quick Revision

| Command   | Purpose                   |
| --------- | ------------------------- |
| `LPUSH`   | Add to LEFT               |
| `RPUSH`   | Add to RIGHT              |
| `LRANGE`  | Get range of elements     |
| `LINDEX`  | Get element by index      |
| `LSET`    | Update element by index   |
| `LPOP`    | Remove from LEFT          |
| `RPOP`    | Remove from RIGHT         |
| `SORT`    | Sort list                 |
| `LLEN`    | Get list length           |
| `LPUSHX`  | LPUSH only if key exists  |
| `RPUSHX`  | RPUSH only if key exists  |
| `LINSERT` | Insert before/after pivot |
| `BLPOP`   | Blocking LEFT pop         |
| `BRPOP`   | Blocking RIGHT pop        |

## Easy Memory Trick

```text
L = LEFT
R = RIGHT
B = BLOCKING
X = ONLY IF KEY EXISTS

LPUSH   → Left Push
RPUSH   → Right Push

LPOP    → Left Pop
RPOP    → Right Pop

BLPOP   → Blocking Left Pop
BRPOP   → Blocking Right Pop

LPUSHX  → Left Push if key Exists
RPUSHX  → Right Push if key Exists
```

# Redis Set Commands

## 1. `SADD` — TO ADD

To add one or more members to a Set.

```redis
SADD key value
```

Example:

```redis
SADD country bangladesh india australia
```

---

## 2. `SPOP` — GET + REMOVE RANDOM ITEM

To get and remove random member(s) from a Set.

```redis
SPOP key
```

Example:

```redis
SPOP country
```

> ⚠️ `SPOP` removes the item.

---

## 3. `SREM` — REMOVE SPECIFIC ITEM

To remove specific member(s) from a Set.

```redis
SREM key value
```

Example:

```redis
SREM country india
```

---

## 4. `SCARD` — COUNT

To count the total number of members in a Set.

```redis
SCARD key
```

Example:

```redis
SCARD country
```

---

## 5. `SMEMBERS` — SEE MEMBERS

To get all members of a Set.

```redis
SMEMBERS key
```

Example:

```redis
SMEMBERS country
```

---

## 6. `SISMEMBER` — CHECK MEMBER

To check whether a specific value exists in a Set.

```redis
SISMEMBER key value
```

Example:

```redis
SISMEMBER country bangladesh
```

Result:

```text
1 → Member exists
0 → Member does not exist
```

---

## 7. `SMOVE` — MOVE MEMBER

To move a member from one Set to another Set.

```redis
SMOVE source destination member
```

Example:

```redis
SMOVE newFriends oldFriends osman
```

> `osman` will be removed from `newFriends` and added to `oldFriends`.

---

## 8. `SRANDMEMBER` — GET RANDOM VALUE

To get a random member from a Set **without removing it**.

```redis
SRANDMEMBER key
```

Example:

```redis
SRANDMEMBER country
```

> ⚠️ `SRANDMEMBER` does NOT remove the member.

---

# Set Operations

## 9. `SUNION` — UNION SETS

To get all unique members from multiple Sets.

```redis
SUNION key1 key2
```

Example:

```redis
SUNION newFriends oldFriends
```

---

## 10. `SUNIONSTORE` — STORE UNION

To perform a union and store the result in a new Set.

```redis
SUNIONSTORE destination key1 key2
```

Example:

```redis
SUNIONSTORE allFriends newFriends oldFriends
```

---

## 11. `SINTER` — INTERSECTION

To get members that exist in **all specified Sets**.

```redis
SINTER key1 key2
```

Example:

```redis
SINTER newFriends oldFriends
```

> Returns only common members.

---

## 12. `SINTERSTORE` — STORE INTERSECTION

To perform an intersection and store the result in another Set.

```redis
SINTERSTORE destination key1 key2
```

Example:

```redis
SINTERSTORE commonFriends newFriends oldFriends
```

---

## 13. `SDIFF` — SET DIFFERENCE

To get members that exist in the **first Set but not in the other Sets**.

```redis
SDIFF key1 key2
```

Example:

```redis
SDIFF newFriends oldFriends
```

> Returns members that are in `newFriends` but not in `oldFriends`.

---

## 14. `SDIFFSTORE` — STORE DIFFERENCE

To perform a Set difference and store the result in another Set.

```redis
SDIFFSTORE destination key1 key2
```

Example:

```redis
SDIFFSTORE onlyNewFriends newFriends oldFriends
```

---

## 15. `SSCAN` — SCAN MEMBERS

To iterate through members of a large Set.

```redis
SSCAN key cursor
```

Example:

```redis
SSCAN country 0
```

> Useful when you don't want to retrieve a very large Set using `SMEMBERS`.

---

# Quick Revision

```text
SADD          → TO ADD
SPOP          → GET + REMOVE RANDOM ITEM
SREM          → REMOVE SPECIFIC ITEM
SCARD         → COUNT MEMBERS
SMEMBERS      → SEE ALL MEMBERS
SISMEMBER     → CHECK MEMBER
SMOVE         → MOVE MEMBER BETWEEN SETS
SRANDMEMBER   → GET RANDOM MEMBER

SUNION        → UNION SETS
SUNIONSTORE   → STORE UNION

SINTER        → GET COMMON MEMBERS
SINTERSTORE   → STORE INTERSECTION

SDIFF         → GET DIFFERENCE
SDIFFSTORE    → STORE DIFFERENCE

SSCAN         → SCAN/ITERATE SET MEMBERS
```

> **Remember:** `SPOP` removes the random member, while `SRANDMEMBER` only reads
> the random member.
