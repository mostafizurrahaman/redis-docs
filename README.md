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
