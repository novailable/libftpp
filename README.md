# libftpp

A small C++20 utility library: serialization, object pools, design patterns, thread-safe I/O, threading primitives, math helpers, and a poll-based TCP client/server with a message protocol.

- Language: C++20
- Platform: POSIX (Linux / macOS). The network module uses `poll`, `socket` and `getaddrinfo`.
- Output: static library `libftpp.a`

## Modules

| Directory | Contents |
|---|---|
| `data_structures/` | `DataBuffer`, `Pool` |
| `design_patterns/` | `Memento`, `Observer`, `Singleton`, `StateMachine` |
| `iostream/` | `ThreadSafeIOStream`, `threadSafeCout`, `threadSafeCerr`, `MutexRegistery` |
| `mathematics/` | `IVector`, `IVector2`, `IVector3`, `Random2DCoordinateGenerator`, `PerlinNoise2D` |
| `threading/` | `ThreadSafeQueue`, `Thread`, `WorkerPool`, `PersistentWorker` |
| `network/` | `Message`, `Client`, `Server`, `Fd` |

Each module has an umbrella header: `data_structures.hpp`, `design_patterns.hpp`, `mathematics.hpp`, `threading.hpp`, `network.hpp`.

## Building and testing

Tests live in the `tests/` directory (the one with the Makefile) and link against `../libftpp.a`.

```bash
make          # build all test binaries into build/
make run      # build and run every test
make tsan     # build and run every test under ThreadSanitizer
make clean    # remove build/
```

Compiler flags: `-Wall -Wextra -Werror -std=c++20 -pthread`.

Test programs: `thread_safe_iostream_test`, `thread_safe_queue_test`, `thread_test`, `worker_pool_test`, `presistent_worker_test`, `message_test`.

---

## data_structures

### DataBuffer

A growable byte buffer with a read cursor. It serializes trivially copyable types and `std::string`.

```cpp
DataBuffer buf;
buf << 42 << 3.5 << std::string("hello");

int i; double d; std::string s;
buf >> i >> d >> s;

buf.rewind();   // move the read cursor back to the start
buf.reset();    // clear all data
```

- `operator<<` / `operator>>` accept any trivially copyable, non-pointer type (checked by `static_assert`).
- Strings are written as a `uint64_t` length followed by the raw bytes.
- Reading past the end throws `std::out_of_range`. A failed string read restores the cursor.
- `size()` returns the number of unread bytes. `empty()` is true when none remain.

### Pool<T>

A fixed-capacity object pool with RAII handles.

```cpp
Pool<MyType> pool;
pool.resize(100);                    // preallocate storage for 100 objects
{
    auto obj = pool.acquire(args...);  // constructs a MyType in a free slot
    obj->doSomething();
}                                    // destroyed and returned to the pool here

pool.capacity();   // total slots
pool.available();  // free slots
```

- `acquire()` throws `std::runtime_error` if no slot is free.
- `Pool::Object` is move-only. Destroying it calls the destructor and returns the slot.
- `resize()` only grows the pool.

---

## design_patterns

### Memento

Derive from `Memento` and implement the two private hooks. `save()` returns a `Snapshot` (a `DataBuffer`) and `load()` restores from one.

```cpp
class Player : public Memento
{
    int hp = 100;
    void _saveToSnapshot(Snapshot& s) const override { s << hp; }
    void _loadFromSnapshot(Snapshot& s) override     { s >> hp; }
};

Player p;
auto snap = p.save();
p.load(snap);
```

### Observer<TEvent>

Subscribe callbacks to events and notify them.

```cpp
Observer<std::string> obs;
obs.subscribe("start", [] { /* ... */ });
obs.notify("start");
```

`TEvent` must be usable as a `std::map` key.

### Singleton<T>

```cpp
Singleton<Config>::instantiate(args...);   // throws if already instantiated
Config* c = Singleton<Config>::instance(); // throws if not instantiated yet
```

### StateMachine<TState>

```cpp
StateMachine<std::string> sm;
sm.addState("idle");
sm.addState("running");
sm.addTransition("idle", "running", [] { /* on transition */ });
sm.addAction("running", [] { /* runs on each update() */ });

sm.transitionTo("running");   // throws std::invalid_argument if the transition isn't defined
sm.update();                  // runs the actions of the current state
sm.remove("idle");            // cannot remove the current state
```

State ids are available through `id(state)` and `current()`. The current state starts at the first state added.

---

## iostream

### ThreadSafeIOStream

A wrapper that makes each `<<` statement an atomic write to its output stream, with an optional per-wrapper prefix.

```cpp
threadSafeCout.setPrefix("[worker] ");
threadSafeCout << "value = " << 42 << '\n';   // one atomic write

threadSafeCout.prompt("Age: ", age);          // locked prompt + read
threadSafeCout >> x;                          // locked extraction
```

- `threadSafeCout` and `threadSafeCerr` are `thread_local`, so each thread has its own prefix and format flags.
- One `<<` statement is emitted as a single unit when the statement ends.
- Format manipulators (`std::hex`, `std::setw`, ...) persist across statements on the same wrapper.
- Mutexes are keyed by the underlying `streambuf`, so wrappers on the same stream share one lock, across threads and across wrapper instances.
- `prompt()` throws `std::ios_base::failure` on EOF and `std::invalid_argument` on bad input. String prompts read a whole line.
- The input and output streams must not share a buffer (`std::invalid_argument`), and streams must outlive the wrapper.

Rules from the header: one wrapper per thread (its internal buffer is not locked), and never use a wrapper inside the arguments of its own `<<` chain.

---

## mathematics

### IVector / IVector2 / IVector3

`IVector<T, N, Derived>` is a CRTP base class for fixed-size vectors. `IVector2<T>` and `IVector3<T>` expose `x`, `y` (and `z`) as members.

```cpp
IVector2<float> a(1.f, 2.f), b(3.f, 4.f);

auto c = a + b;          // component-wise
auto d = a * 2.5;        // scalar, result type follows C++ promotion
auto e = 2 * a;
float dp  = a.dot(b);
auto  len = a.length();
auto  n   = a.normalize();   // zero vector if length is 0
auto  perp = a.cross();      // 2D perpendicular
auto  area = a.cross(b);     // 2D scalar cross
```

- Division by a zero component or zero scalar throws `std::runtime_error`.
- `cross(other)` exists for N = 2, 3 and 7. `wedge(other)` exists for N >= 2 but needs a derived template that accepts the result dimension.
- Equality is exact (no epsilon).

See `docs/IVector.md` for the full reference.

### Random2DCoordinateGenerator

A deterministic hash-style generator: the same seed and `(x, y)` always give the same `long long`.

```cpp
Random2DCoordinateGenerator rng(1234);   // or default-constructed for a random seed
long long v = rng(x, y);
```

### PerlinNoise2D

```cpp
PerlinNoise2D noise;
float v = noise.sample(x, y);
```

Gradients come from `Random2DCoordinateGenerator`. The default constructor uses a random seed.

---

## threading

### ThreadSafeQueue<T>

A mutex-protected double-ended queue.

```cpp
ThreadSafeQueue<int> q;
q.push_back(1);
q.push_front(0);
int a = q.pop_front();   // throws std::out_of_range if empty
int b = q.pop_back();
q.size(); q.empty();
```

### Thread

A named thread wrapper. Nothing runs until `start()`.

```cpp
Thread t("worker", [] { threadSafeCout << "hi\n"; });   // prints "[worker] hi"
t.start();
t.stop();   // joins
```

- The name becomes the `threadSafeCout` / `threadSafeCerr` prefix inside the thread.
- Exceptions thrown by the function are reported to `threadSafeCerr`.
- `start()` throws `std::logic_error` if already running. `stop()` from inside the thread throws `std::logic_error`. The destructor joins.
- An empty function throws `std::invalid_argument`.

### WorkerPool

A fixed pool of worker threads consuming a job queue.

```cpp
WorkerPool pool(4);                       // 0 becomes 1; default is hardware_concurrency()
pool.addJob([] { /* work */ });
pool.addJob(std::make_shared<MyJob>());   // MyJob derives from WorkerPool::IJobs
pool.threadCount();
```

- Idle workers sleep (no spinning).
- Exceptions thrown by jobs are logged to `threadSafeCerr` and do not kill the worker.
- The destructor finishes the backlog before joining.
- Jobs may submit further jobs.

### PersistentWorker

One background thread that runs a set of named tasks repeatedly, in insertion order, in a loop.

```cpp
PersistentWorker w;
w.addTask("poll", [] { /* runs every lap */ });
w.addTask("poll", newJob);   // same name: replaces the job
w.removeTask("poll");
```

- The task list is a copy-on-write snapshot, so `addTask` and `removeTask` never block on a running job. Changes take effect between laps.
- When the list is empty the worker sleeps.
- Exceptions are reported to `threadSafeCerr` with the task name.
- Empty names are rejected with a message on `threadSafeCerr`.

---

## network

### Message

A typed message with a binary payload.

```cpp
Message m(1);                       // type = 1
m << 42 << std::string("hello") << std::vector<int>{1, 2, 3};

int i; std::string s; std::vector<int> v;
m >> i >> s >> v;                   // read in the same order
```

Supported types: trivially copyable types, and sequences (`std::string`, `std::vector`, `std::deque`, `std::list`, nested sequences). Arrays and pointers are rejected at compile time.

Sequences are written as a `uint64_t` count followed by the elements. Payload values are written in host byte order.

Wire format (`encode()` / `Message::decode(buffer)`):

```
[ uint32 length ][ int32 type ][ payload ... ]     (length and type big-endian)
length = 4 + payload size, maximum Message::maxSize (64 MiB)
```

- `decode()` returns `std::nullopt` while a frame is incomplete (the buffer is left untouched). On success it consumes the frame from the buffer.
- `decode()` throws `std::runtime_error` for a malformed length.
- Reading past the end throws `std::out_of_range`. A failed read restores the read position and leaves the target variable unchanged.

### Server

A single-threaded, non-blocking TCP server built on `poll()`.

```cpp
Server server;
server.defineAction(1, [&](long long& clientId, const Message& m) {
    std::string text;
    m >> text;

    Message reply(2);
    reply << ("echo: " + text);
    server.sendTo(reply, clientId);
});

server.start(54321);
while (running)
    server.update();       // accept, read, dispatch, write
```

- `defineAction(type, handler)` registers a handler per message type. Messages with no handler are ignored.
- `sendTo`, `sendToArray`, `sendToAll` queue data into each client's outbox. It is written to the socket by `update()`.
- Clients that disconnect or send malformed frames are removed automatically.
- Client ids are `long long`, assigned incrementally from 1.
- `update()` blocks in `poll()` for up to 1000 ms when there is no activity.
- `Server` is not thread-safe: call all of its methods from one thread.

### Client

```cpp
Client client;
client.defineAction(2, [](const Message& m) { /* handle reply */ });
client.connect("127.0.0.1", 54321);

Message m(1);
m << std::string("hello");
client.send(m);            // blocking send (5 s timeout per stall)

while (connected)
    client.update();       // non-blocking receive + dispatch
```

- `update()` must be called repeatedly. It reads whatever has arrived and dispatches complete messages.
- The client disconnects itself on error, on a failed send, or when the server closes the connection.
- Name resolution uses `getaddrinfo`, so IPv4 and IPv6 hosts work.

### Fd

A move-only RAII wrapper around a file descriptor (`get()`, implicit `int` conversion, `close()`, `setNBlock()`). It closes the descriptor on destruction.

---

## Error handling summary

| Situation | Exception |
|---|---|
| Read past end of `DataBuffer` / `Message` | `std::out_of_range` |
| Pop from empty `ThreadSafeQueue` | `std::out_of_range` |
| Vector division by zero | `std::runtime_error` |
| Malformed message frame | `std::runtime_error` |
| Empty job / function passed to `Thread` / `WorkerPool` | `std::invalid_argument` |
| `Thread::start()` twice, or `stop()` from inside | `std::logic_error` |
| `Singleton` instantiated twice / used before instantiation | `std::runtime_error` |
| `StateMachine` unknown state / undefined transition | `std::invalid_argument` |
| `Pool::acquire()` with no free slot | `std::runtime_error` |
| Socket creation / bind / connect failure | `std::runtime_error` |

## Notes

- The network module requires a POSIX system.
- `PersistentWorker`'s header is `persistent_worker.hpp`. The Makefile and test file use the spelling `presistent_worker`, so check that the names match on your side.