# Kuyil Notes

Learnings collected while reimplementing Redis internals.

## Divergences from the Redis Internals series

- **Python instead of Go** — the course implements in Go; Kuyil is Python.
- **MessagePack instead of RESP** — typed wire protocol, so command args
  may arrive as real ints/floats, not just bytes. Consequence: Kuyil is
  not a drop-in Redis replacement and needs its own client.
- **`kuyil://` connection URLs** — like `redis://`/`rediss://`, the CLI
  takes a scheme-prefixed URL (`kuyil://host[:port]`). It is a
  client-side convention only: the URL is parsed into host/port before
  opening the socket; nothing goes on the wire. No `kuyils://` — that
  would mean TLS.
- **Expires index instead of radix tree** — Kuyil samples TTL keys via a
  dense list + position map (O(1) sample and delete). A compressed radix
  tree keyed by name (the Redis 7 `db->expires` design) was also
  implemented and evaluated — it folds dict and index into one structure
  and samples via random walks — but the simpler list index was kept;
  the rax work remains in git history.
- **AOF: buffered flush + canonicalized TTLs** — the series appends each
  write command to the file as received. Kuyil buffers record()s and
  does one write() per event-loop iteration (Redis's beforeSleep), and
  rewrites relative expirations into absolute EXPIREAT deadlines before
  logging — matching real Redis's PEXPIREAT rewrite so a replay doesn't
  restart the clock.
- **Visible value types instead of hidden encodings** — Redis stores
  every value as a string and keeps a private encoding (int / embstr /
  raw); GET always returns a string. Kuyil currently stores the msgpack
  type as-is, so a programmatic client gets an int back for an int. Not
  yet decided whether to switch to the Redis model when implementing the
  object/encoding episode (see "Redis objects: type vs encoding").

## Topic notes

### Variadic command parsing

- Real Redis SET takes variadic options:
  SET key value [NX|XX] [GET] [EX s|PX ms|EXAT t|PXAT t|KEEPTTL].
- Parsed by walking argv in a loop — each option consumes itself plus
  however many arguments it needs (NX takes 0, EX takes 1). Fixed
  arity checks can't express this.

### Expiry

- **Lazy (passive):** on access, if expires_at <= now, evict and report
  missing. Implemented in Store.get().
- **Active:** Redis samples keys from its secondary expires dictionary.
  In Redis 6.0/6.2, the default batch is 20 keys and the cycle repeats
  while more than 10% of the sampled keys are expired, subject to a
  time budget. This is adaptive cleanup, not a full scan.
- Redis stores expiration metadata separately from the main keyspace.
  Kuyil mirrors this with Store._expires.
- Kuyil maintains a dense list and key-to-position map alongside the
  expires dictionary. Python dict has no O(1) random-entry operation;
  this index lets us sample keys without copying the entire dictionary.
- **Time budget:** Redis 6's slow cycle uses up to 25% of the server.hz
  period. At the default 10 Hz, that is 25 ms per 100 ms period. Kuyil
  uses the same starting values in its epoll event loop.
- **Scope:** Kuyil currently implements the slow cycle only. Redis also
  has a fast cycle, multiple databases, tunable active-expire effort,
  and replication/AOF propagation, which are outside this step.
- **Why no GC/sweeper thread:** single-threaded is the value — every
  command runs atomically with zero locking. A sweeper thread touching
  dict/expires would force locks around every command and concurrent
  data structures throughout. Expiry is also only an optimization
  (passive expiry already guarantees correctness), so it can be
  best-effort sampling rather than a thorough scan, bounded by a time
  budget for predictable tail latency. Same pattern as incremental
  rehashing and active defrag. Redis does use BIO threads, but only
  for offloadable blocking work (UNLINK, fsync) — never core state.
- EXPIRE key 0 (or negative) deletes immediately.
- TTL sentinels: -2 missing, -1 no expiry. int() truncation can report
  0 for sub-second keys — faithful to Redis.
- SET without an expiry option clears an existing TTL on the key.

### Stored values as objects

- Values are stored as StoreEntry (value + future metadata) rather than
  bare values — the seed of Redis's robj, which carries type, encoding,
  and LRU metadata alongside the value.

### Value types: the server keeps them, the CLI sends only strings

- The server is type-preserving: decoder.feed() returns native Python
  types from msgpack, StoreEntry.value is typed `object` on purpose, and
  GET returns the stored value unconverted. An int stored comes back as
  an int, a str as a str — msgpack has distinct wire types for them
  (5 → \x05, "5" → \xa1 5).
- The CLI cannot send anything but strings: shlex.split always yields
  str, so `SET k 5`, `SET k '5'` and `SET k "5"` produce identical bytes
  and store the string "5". Quotes only group words (keep spaces in one
  argument); they never carry a type. Even if the user means an int, the
  intent is lost at shlex, and the value is a string end to end.
- Only programmatic clients (msgpack.packb(['SET', 'k', 5])) can store
  real ints/floats/bools/nil.
- Commands that need a number convert at the command boundary — EXPIRE,
  EXPIREAT and SET's EX use float(), which accepts both "5" and 5. This
  is the same model as Redis, which parses string args with string2ll.
- Net effect: through our CLI Kuyil behaves exactly like Redis, where
  values are always strings. Typed values are a Kuyil-only capability
  that the CLI doesn't use.
- Known display gap: the CLI uses print(), so a stored int 5 and a
  stored string "5" (or None and "None") look identical. repr() output,
  like redis-cli's (integer) / quoted strings, would make it visible.
- Keys are not type-agnostic: SET rejects non-str keys, like Redis.

### Redis objects: type vs encoding

- Redis wraps every value in an object (robj) with two separate fields:
  - type: the client-facing data structure (string, list, hash, set,
    zset). It decides which commands are allowed; a wrong command gives
    WRONGTYPE.
  - encoding: the private in-memory layout, chosen by Redis and free to
    change without the client noticing.
- Many commands point to one type; each type has several encodings:

  ```
  SET GET INCR APPEND   -> string -> int | embstr | raw
  LPUSH RPUSH LPOP LSET -> list   -> listpack | quicklist
  HSET HGET HINCRBY     -> hash   -> listpack | hashtable
  SADD SREM SISMEMBER   -> set    -> intset | listpack | hashtable
  ZADD ZINCRBY ZRANGE   -> zset   -> listpack | skiplist
  ```

- The type comes from the command family that created the key, not the
  command name. Naming trap: the SET command creates a string; the set
  type comes from SADD.
- Strings: the encoding comes from the value. An integer that fits in a
  signed 64-bit long gets int, short strings embstr (<= 44 bytes), long
  ones raw. Floats get no special encoding: "3.14" is embstr, and
  INCRBYFLOAT parses the string and stores a string back.
- Collections: the encoding comes mostly from size. Small ones use
  compact arrays (listpack, intset); past configurable thresholds they
  switch to hash tables / skiplists. Conversions are mostly one-way
  (APPEND turns int into raw; Redis doesn't shrink a hashtable back).
- INCR: check type is string (else WRONGTYPE) -> parse the value as an
  integer (the int encoding is a fast path; a raw "12" also parses) ->
  add 1 -> store with int encoding. GET still returns the string form.
  Each type has its own increments (INCR*, HINCRBY, ZINCRBY).
- Why Redis hides the type instead of returning 12 as an int: one value
  serves many commands (INCR, APPEND, GETRANGE, SETBIT read the same
  bytes differently); encodings change, so an exposed type would flip
  between int and string for the same key; languages disagree on int
  ranges (JS is exact only to 2^53); the int encoding still saves memory
  (value kept in the pointer field, shared objects for 0-9999); and a
  one-data-type protocol (RESP2 bulk strings) is trivial to implement.
- Applications using Redis therefore convert values themselves
  (int(r.get(...))), based on their own data model. Integer *replies*
  (INCR, DEL, TTL) are the exception: they come back as real ints.
- Kuyil today: StoreEntry has only `value`. Following Redis would mean
  adding private type/encoding fields, deciding the encoding at SET
  time, implementing INCR/DECR on top, and returning strings from GET.
  msgpack also shows the cross-language risk concretely: packb(2**64)
  raises OverflowError, while the same number as a string is fine.

### Event loop & concurrency

- Single-threaded: Linux epoll watches the listen socket plus every
  client fd; readable events drive per-client ClientConnection state
  machines. EPOLLOUT is watched only while response bytes are pending.

### Pipelining

- The server supports client pipelining for free: msgpack frames are
  self-delimiting and MessageDecoder.feed() returns all complete
  messages per recv(), so N commands in one write produce N buffered
  responses in one read. Pipelining is a client-side optimization —
  the server cannot tell batched bytes from trickled ones.
- cli.py batches commands separated by | : each segment is shlex-split,
  all requests are concatenated into one sendall(), then the client
  recvs until all N responses arrive (responses may span TCP reads).
- Response pairing is positional — like RESP, there are no request IDs;
  TCP byte order guarantees the k-th response belongs to the k-th
  request.

### Persistence (AOF)

- Three layers, three costs — record() appends to a memory buffer per
  write command (~µs, no syscall); flush() does one write() per
  event-loop iteration into the OS page cache (Redis's beforeSleep); a
  dedicated thread calls os.fsync() ~once/second (appendfsync everysec).
- The fsync thread is our mini-BIO: it touches only the file descriptor,
  never _data/_expires — the legitimate thread exception (like Redis's
  bio.c: fsync, close, lazyfree), so the single-threaded-data rule holds.
- write() vs fsync() need no locks: the page cache is kernel-synchronized
  shared state — a racing write simply lands in the next fsync window,
  inside the "lose ≤1s" promise.
- Canonicalization before logging: EXPIRE/SET-EX become EXPIREAT with the
  absolute deadline — deterministic replay (real Redis logs PEXPIREAT).
  EXPIREAT is a new user-facing command for this.
- Expiry deletions are NOT logged: replaying SET + EXPIREAT reproduces
  the expiration by itself. (Real Redis propagates expired-key DELs to
  the AOF mainly for replica consistency.)
- Crash tolerance is free: msgpack is self-delimiting, so a torn final
  frame simply stops the replay — no checksum/length framing needed.
- load() reads in 64 KB chunks through the same incremental decoder —
  file.read() of a multi-GB AOF would need multi-GB RAM plus a Python
  object list far larger than the raw bytes. Chunked feeding costs the
  same wall time at ~64 KB working memory; split frames stay buffered
  in the Unpacker, identical to split TCP reads.
- No AOF rewrite yet: compaction via fork() (child serializes a COW
  snapshot, parent keeps serving) is the planned follow-up.
