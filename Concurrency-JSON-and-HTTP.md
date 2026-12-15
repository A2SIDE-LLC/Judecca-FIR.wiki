[日本語](Concurrency-JSON-and-HTTP-ja) · **English** · [한국어](Concurrency-JSON-and-HTTP-ko)

# Concurrency, JSON & HTTP/HTTPS (TLS) (`v1.1.0`)

`judeccaFIR 1.1.0` expands the `--with-stdlib` runtime so pure `.jds` programs can use **multithreading**, **lock-free atomics**, **mutexes**, **bounded MPMC channels**, **string literals & JSON**, and **HTTP/1.1 & HTTPS (TLS)** directly with zero external C boilerplate.

---

## 1. Concurrency Primitives

### Multithreading

| Built-in | Signature | Description |
|---|---|---|
| `thread_spawn` | `thread_spawn(worker, arg) -> tid` | Spawns `worker(arg)` on a new OS thread (`pthread`) and returns handle `tid` |
| `thread_join` | `thread_join(tid) -> result` | Waits for thread `tid` to finish and returns its `word` result |

### Atomics (Lock-Free)

| Built-in | Signature | Description |
|---|---|---|
| `atomic_new` | `atomic_new(init) -> a` | Allocates a 64-bit atomic integer initialized to `init` |
| `atomic_load` | `atomic_load(a) -> val` | Atomically loads the current value |
| `atomic_store` | `atomic_store(a, val)` | Atomically stores `val` |
| `atomic_add` | `atomic_add(a, delta) -> old` | Atomically adds `delta` and returns the previous value |
| `atomic_cas` | `atomic_cas(a, expected, desired) -> 0\|1` | Compare-and-swap; returns `1` on success, `0` on mismatch |

### Mutexes

| Built-in | Signature | Description |
|---|---|---|
| `mutex_new` | `mutex_new() -> m` | Creates a new mutex |
| `mutex_lock` | `mutex_lock(m)` | Acquires the mutex |
| `mutex_unlock` | `mutex_unlock(m)` | Releases the mutex |

### Bounded MPMC Channels

| Built-in | Signature | Description |
|---|---|---|
| `chan_new` | `chan_new(capacity) -> ch` | Creates a bounded multi-producer, multi-consumer channel |
| `chan_send` | `chan_send(ch, val) -> status` | Sends `val` into the channel (blocks when full; errors if closed) |
| `chan_recv` | `chan_recv(ch) -> val` | Receives a value from the channel (blocks when empty) |
| `chan_close` | `chan_close(ch)` | Closes the channel and wakes waiting threads |

### Complete 4-Thread Runnable `.jds` Example

Four worker threads pull 40 items (`1..=40`, sum = `820`) from a bounded MPMC channel while the producer coordinates with a mutex and atomic counter:

```jds
// concurrency_demo.jds
word u64;

fn worker(arg: word) -> word {
    // arg carries the channel handle
    let sum: word = 0;
    let i: word = 0;
    while i < 10 {
        let v: word = chan_recv(arg);
        sum = sum + v;
        i = i + 1;
    }
    return sum;
}

fn main() -> word {
    let ch: word = chan_new(64);
    let total_sent: word = atomic_new(0);
    let mtx: word = mutex_new();

    // Spawn 4 worker threads
    let t1: word = thread_spawn(worker, ch);
    let t2: word = thread_spawn(worker, ch);
    let t3: word = thread_spawn(worker, ch);
    let t4: word = thread_spawn(worker, ch);

    // Push 1..=40 into the channel (sum = 820)
    let n: word = 1;
    while n <= 40 {
        mutex_lock(mtx);
        chan_send(ch, n);
        atomic_add(total_sent, 1);
        mutex_unlock(mtx);
        n = n + 1;
    }

    // Join all 4 workers and sum partial results
    let r1: word = thread_join(t1);
    let r2: word = thread_join(t2);
    let r3: word = thread_join(t3);
    let r4: word = thread_join(t4);

    chan_close(ch);

    let sent: word = atomic_load(total_sent);
    if sent != 40 {
        return 1;
    }
    return r1 + r2 + r3 + r4;
}
```

```bash
./judeccaFIR run concurrency_demo.jds --with-stdlib --function main --print-result
# Output: 820
```

---

## 2. `.jds` String Literals & JSON API

`v1.1.0` adds first-class `"..."` string literals in `.jds` alongside a built-in JSON parser and serializer:

| Built-in | Signature | Description |
|---|---|---|
| `json_new_obj` | `json_new_obj() -> obj` | Allocates an empty JSON object `{}` |
| `json_set_int` | `json_set_int(obj, key, val)` | Sets an integer field on a JSON object |
| `json_parse` | `json_parse(str) -> obj` | Parses a JSON string and returns an object handle |
| `json_get_int` | `json_get_int(obj, key) -> val` | Reads an integer field by key |
| `json_has_key` | `json_has_key(obj, key) -> 0\|1` | Returns `1` if `key` exists, `0` otherwise |
| `json_stringify` | `json_stringify(obj) -> str` | Serializes a JSON object into a string |
| `json_free` | `json_free(obj)` | Frees a JSON object handle |

---

## 3. HTTP/1.1 & HTTPS (TLS)

The networking stdlib provides both an embedded HTTP/1.1 server and an HTTP/HTTPS client. For `https://` URLs, TLS is loaded dynamically via **`dlopen(libssl)`** at runtime — keeping **zero static OpenSSL link dependency** in both the compiler and produced binaries.

| Built-in | Signature | Description |
|---|---|---|
| `http_listen` | `http_listen(port) -> srv` | Starts an HTTP/1.1 listener (`port = 0` binds an ephemeral port) |
| `http_server_port` | `http_server_port(srv) -> port` | Returns the bound TCP listening port |
| `http_accept_reply` | `http_accept_reply(srv, status, body)` | Accepts one request and replies with HTTP `status` and `body` |
| `http_get` | `http_get(url) -> resp` | Sends an HTTP/1.1 or HTTPS GET request |
| `http_post` | `http_post(url, body) -> resp` | Sends an HTTP/1.1 or HTTPS POST request |
| `http_resp_status` | `http_resp_status(resp) -> code` | Returns the HTTP status code (e.g. `200`) |
| `http_resp_body` | `http_resp_body(resp) -> str` | Returns the response body string |
| `http_close` | `http_close(handle)` | Closes a server or response handle |

### Runnable HTTP Server + Client + JSON Example

A self-contained `.jds` program that spawns an HTTP server on a background thread, serves a JSON response, fetches it via `http_get`, and parses the result:

```jds
// http_json_demo.jds
word u64;

fn server_thread(srv: word) -> word {
    let payload: word = json_new_obj();
    json_set_int(payload, "status", 200);
    json_set_int(payload, "answer", 42);
    let body: word = json_stringify(payload);

    http_accept_reply(srv, 200, body);
    json_free(payload);
    return 0;
}

fn main() -> word {
    let srv: word = http_listen(18080);
    let port: word = http_server_port(srv);
    if port != 18080 {
        http_close(srv);
        return 1;
    }

    let tid: word = thread_spawn(server_thread, srv);

    let resp: word = http_get("http://127.0.0.1:18080/api");
    let code: word = http_resp_status(resp);
    let raw: word = http_resp_body(resp);

    let parsed: word = json_parse(raw);
    let ok: word = json_has_key(parsed, "answer");
    let ans: word = json_get_int(parsed, "answer");

    json_free(parsed);
    http_close(resp);
    thread_join(tid);
    http_close(srv);

    if code != 200 {
        return 2;
    }
    if ok != 1 {
        return 3;
    }
    return ans;
}
```

```bash
./judeccaFIR run http_json_demo.jds --with-stdlib --function main --print-result
# Output: 42
```

> **HTTPS (TLS) & Runtime Hardening (`v1.2.7–v1.2.8`):** Calling `http_get("https://example.com/")` or `http_post("https://...", body)` dynamically loads the system's `libssl.so` via `dlopen(libssl)` on demand — no `-lssl` build flag or OpenSSL headers are needed — and enforces strict certificate and hostname verification (`SSL_VERIFY_PEER` + `SSL_set1_host`). Shared `pthread` state uses C11 `_Atomic` synchronization.
