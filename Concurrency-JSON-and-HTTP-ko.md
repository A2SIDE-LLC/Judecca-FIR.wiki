[日本語](Concurrency-JSON-and-HTTP-ja) · [English](Concurrency-JSON-and-HTTP) · **한국어**

# 동시성, JSON 및 HTTP/HTTPS (TLS) (`v1.1.0`)

`judeccaFIR 1.1.0`에서는 `--with-stdlib` 런타임이 확장되어 순수 `.jds` 코드만으로 **멀티스레딩**, **원자적 연산(Atomics)**, **뮤텍스(Mutex)**, **유계 MPMC 채널**, **문자열 리터럴 및 JSON**, 그리고 **HTTP/1.1 & HTTPS (TLS)**를 별도의 C 글루 코드 없이 직접 사용할 수 있습니다.

---

## 1. 동시성 프리미티브

### 멀티스레딩

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `thread_spawn` | `thread_spawn(worker, arg) -> tid` | 새 OS 스레드(`pthread`)에서 `worker(arg)`를 실행하고 스레드 핸들 `tid` 반환 |
| `thread_join` | `thread_join(tid) -> result` | 스레드 `tid` 종료를 대기하고 반환값(`word`)을 수신 |

### 원자적 연산 (Lock-Free Atomics)

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `atomic_new` | `atomic_new(init) -> a` | 초기값 `init`을 갖는 64비트 원자적 정수 할당 |
| `atomic_load` | `atomic_load(a) -> val` | 현재 값을 원자적으로 읽기 |
| `atomic_store` | `atomic_store(a, val)` | `val`을 원자적으로 쓰기 |
| `atomic_add` | `atomic_add(a, delta) -> old` | 원자적으로 `delta`를 더하고 이전 값 반환 |
| `atomic_cas` | `atomic_cas(a, expected, desired) -> 0\|1` | Compare-And-Swap (일치하여 갱신 시 `1`, 실패 시 `0`) |

### 뮤텍스 (Mutexes)

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `mutex_new` | `mutex_new() -> m` | 새 뮤텍스 생성 |
| `mutex_lock` | `mutex_lock(m)` | 뮤텍스 잠금 획득 |
| `mutex_unlock` | `mutex_unlock(m)` | 뮤텍스 잠금 해제 |

### 유계 MPMC 채널 (Bounded MPMC Channels)

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `chan_new` | `chan_new(capacity) -> ch` | 최대 `capacity` 크기의 유계 다중 생산자-다중 소비자(MPMC) 채널 생성 |
| `chan_send` | `chan_send(ch, val) -> status` | 채널에 `val` 전송 (가득 차면 블로킹, 닫힌 채널이면 오류) |
| `chan_recv` | `chan_recv(ch) -> val` | 채널에서 값 수신 (비어 있으면 블로킹) |
| `chan_close` | `chan_close(ch)` | 채널을 닫고 대기 중인 스레드를 깨움 |

### 실행 가능한 4스레드 `.jds` 예제

4개의 워커 스레드가 유계 MPMC 채널에서 `1..=40` (합계 `820`)을 나누어 수신하고, 생산자가 뮤텍스와 원자적 카운터로 동기화하는 완전한 예제입니다.

```jds
// concurrency_demo.jds
word u64;

fn worker(arg: word) -> word {
    // arg로 채널 핸들을 전달받음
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

    // 4개의 워커 스레드 생성
    let t1: word = thread_spawn(worker, ch);
    let t2: word = thread_spawn(worker, ch);
    let t3: word = thread_spawn(worker, ch);
    let t4: word = thread_spawn(worker, ch);

    // 1..=40을 채널에 전송 (합계 = 820)
    let n: word = 1;
    while n <= 40 {
        mutex_lock(mtx);
        chan_send(ch, n);
        atomic_add(total_sent, 1);
        mutex_unlock(mtx);
        n = n + 1;
    }

    // 4개 스레드 조인 및 결과 합산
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

## 2. `.jds` 문자열 리터럴 및 JSON API

`v1.1.0`부터 `.jds`에서 `"..."` 문자열 리터럴이 기본 지원되며, 내장 JSON 파서/직렬화기를 통해 구조화된 데이터를 바로 다룰 수 있습니다.

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `json_new_obj` | `json_new_obj() -> obj` | 빈 JSON 객체 `{}` 생성 |
| `json_set_int` | `json_set_int(obj, key, val)` | JSON 객체에 정수 필드 설정 |
| `json_parse` | `json_parse(str) -> obj` | JSON 문자열을 파싱하여 객체 핸들 반환 |
| `json_get_int` | `json_get_int(obj, key) -> val` | 키에 해당하는 정수 값 조회 |
| `json_has_key` | `json_has_key(obj, key) -> 0\|1` | 키가 존재하면 `1`, 없으면 `0` 반환 |
| `json_stringify` | `json_stringify(obj) -> str` | JSON 객체를 문자열로 직렬화 |
| `json_free` | `json_free(obj)` | JSON 객체 핸들 메모리 해제 |

---

## 3. HTTP/1.1 및 HTTPS (TLS)

네트워킹 표준 라이브러리는 내장 HTTP/1.1 서버와 HTTP/HTTPS 클라이언트를 제공합니다. `https://` 요청 시 런타임이 **`dlopen(libssl)`**로 시스템 TLS 라이브러리를 동적 로드하므로, 컴파일러와 생성된 바이너리 모두 **정적 OpenSSL 링크 의존성이 0%**입니다.

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `http_listen` | `http_listen(port) -> srv` | HTTP/1.1 리스너 시작 (`port = 0`이면 임시 포트 자동 할당) |
| `http_server_port` | `http_server_port(srv) -> port` | 바인딩된 실제 리스닝 포트 번호 반환 |
| `http_accept_reply` | `http_accept_reply(srv, status, body)` | 요청 1건을 수락하고 상태 코드와 본문으로 응답 |
| `http_get` | `http_get(url) -> resp` | HTTP/1.1 또는 HTTPS GET 요청 전송 |
| `http_post` | `http_post(url, body) -> resp` | HTTP/1.1 또는 HTTPS POST 요청 전송 |
| `http_resp_status` | `http_resp_status(resp) -> code` | HTTP 응답 상태 코드(예: `200`) 반환 |
| `http_resp_body` | `http_resp_body(resp) -> str` | HTTP 응답 본문 문자열 반환 |
| `http_close` | `http_close(handle)` | 서버 또는 응답 핸들 닫기 |

### 실행 가능한 HTTP 서버 + 클라이언트 + JSON 예제

백그라운드 스레드에서 HTTP 서버를 열고 JSON 응답을 내려준 뒤, 메인 스레드에서 `http_get`과 `json_parse`로 검증하는 자가 완결형 예제입니다.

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

> **HTTPS (TLS) 및 런타임 보안 강화 (`v1.2.7–v1.2.8`):** `http_get("https://example.com/")` 또는 `http_post("https://...", body)` 호출 시 런타임이 필요할 때 `dlopen(libssl)`로 시스템 `libssl.so`를 동적 로드하며(빌드 시 `-lssl` 링크 플래그나 OpenSSL 헤더 불필요), `SSL_VERIFY_PEER`와 `SSL_set1_host`를 통한 엄격한 인증서·호스트명 검증을 강제합니다. `pthread` 공유 상태는 C11 `_Atomic` 동기화를 사용합니다.
