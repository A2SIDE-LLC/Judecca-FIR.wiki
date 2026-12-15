**日本語** · [English](Concurrency-JSON-and-HTTP) · [한국어](Concurrency-JSON-and-HTTP-ko)

# 並行処理・JSON・HTTP/HTTPS (TLS)（`v1.1.0`）

`judeccaFIR 1.1.0` では、`--with-stdlib` ランタイムが拡張され、純粋な `.jds` コードから **マルチスレッド**、**アトミック操作**、**ミューテックス**、**有界 MPMC チャネル**、**文字列リテラル & JSON パーサ／シリアライザ**、そして **HTTP/1.1 & HTTPS (TLS)** を直接利用できるようになりました。

---

## 1. 並行処理プリミティブ

### マルチスレッド

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `thread_spawn` | `thread_spawn(worker, arg) -> tid` | 関数 `worker(arg)` を新しい OS スレッド（`pthread`）で起動し、スレッドハンドル `tid` を返す |
| `thread_join` | `thread_join(tid) -> result` | スレッド `tid` の完了を待機し、その戻り値を返す |

### アトミック操作（Lock-Free）

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `atomic_new` | `atomic_new(init) -> a` | 初期値 `init` の 64 ビットアトミック変数を確保 |
| `atomic_load` | `atomic_load(a) -> val` | アトミックに値を読み取る |
| `atomic_store` | `atomic_store(a, val)` | アトミックに値を書き込む |
| `atomic_add` | `atomic_add(a, delta) -> old` | アトミックに加算し、加算前の値を返す |
| `atomic_cas` | `atomic_cas(a, expected, desired) -> 0\|1` | Compare-And-Swap（一致して更新できれば `1`、それ以外は `0`） |

### ミューテックス

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `mutex_new` | `mutex_new() -> m` | 新しいミューテックスを作成 |
| `mutex_lock` | `mutex_lock(m)` | ミューテックスをロック |
| `mutex_unlock` | `mutex_unlock(m)` | ミューテックスをアンロック |

### 有界 MPMC チャネル

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `chan_new` | `chan_new(capacity) -> ch` | 最大 `capacity` 要素を保持できる有界 MPMC チャネルを作成 |
| `chan_send` | `chan_send(ch, val) -> status` | チャネルへ `val` を送信（満杯時はブロック、クローズ済みはエラー） |
| `chan_recv` | `chan_recv(ch) -> val` | チャネルから値を受信（空時はブロック） |
| `chan_close` | `chan_close(ch)` | チャネルをクローズして待機中スレッドを起床 |

### 実行可能な 4 スレッド `.jds` サンプル

4 つのワーカースレッドが共有アトミックカウンタ・ミューテックス・有界 MPMC チャネルを協調して使用する完全な例です。

```jds
// concurrency_demo.jds
word u64;

fn worker(arg: word) -> word {
    // arg にはチャネルハンドルを渡す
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

    // 4 つのワーカースレッドを起動
    let t1: word = thread_spawn(worker, ch);
    let t2: word = thread_spawn(worker, ch);
    let t3: word = thread_spawn(worker, ch);
    let t4: word = thread_spawn(worker, ch);

    // 1..=40 をチャネルへ投入（合計 = 820）
    let n: word = 1;
    while n <= 40 {
        mutex_lock(mtx);
        chan_send(ch, n);
        atomic_add(total_sent, 1);
        mutex_unlock(mtx);
        n = n + 1;
    }

    // 4 スレッドすべての計算結果を集計
    let r1: word = thread_join(t1);
    let r2: word = thread_join(t2);
    let r3: word = thread_join(t3);
    let r4: word = thread_join(t4);

    chan_close(ch);

    // 検証: 送信数 40、合計 820
    let sent: word = atomic_load(total_sent);
    if sent != 40 {
        return 1;
    }
    // 820 % 256 = 52（または --print-result で 820 を確認）
    return r1 + r2 + r3 + r4;
}
```

```bash
./judeccaFIR run concurrency_demo.jds --with-stdlib --function main --print-result
# Output: 820
```

---

## 2. `.jds` 文字列リテラルと JSON API

`v1.1.0` から `.jds` で `"..."` 文字列リテラルが直接サポートされ、JSON の構築・パース・シリアライズが組み込み関数で完結します。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `json_new_obj` | `json_new_obj() -> obj` | 空の JSON オブジェクト `{}` を作成 |
| `json_set_int` | `json_set_int(obj, key, val)` | オブジェクトに整数フィールドを設定 |
| `json_parse` | `json_parse(str) -> obj` | JSON 文字列をパースしてオブジェクトハンドルを返す |
| `json_get_int` | `json_get_int(obj, key) -> val` | キーに対応する整数値を取得 |
| `json_has_key` | `json_has_key(obj, key) -> 0\|1` | キーが存在すれば `1`、存在しなければ `0` |
| `json_stringify` | `json_stringify(obj) -> str` | JSON オブジェクトを文字列へシリアライズ |
| `json_free` | `json_free(obj)` | JSON オブジェクトのメモリを解放 |

---

## 3. HTTP/1.1 & HTTPS (TLS)

HTTP サーバー・クライアントに加え、`https://` URL に対しては **動的 `dlopen(libssl)`** によって TLS を透過的に有効化します。コンパイラ本体や生成バイナリに **OpenSSL への静的リンク依存は一切ありません**。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `http_listen` | `http_listen(port) -> srv` | 指定ポートで HTTP/1.1 サーバーを起動（`port = 0` でエフェメラルポート自動割り当て） |
| `http_server_port` | `http_server_port(srv) -> port` | バインドされた実際のリスニングポート番号を取得 |
| `http_accept_reply` | `http_accept_reply(srv, status, body)` | 1 件の接続を受理し、ステータスコードとレスポンスボディを返却 |
| `http_get` | `http_get(url) -> resp` | `http://` または `https://` へ GET リクエストを送信 |
| `http_post` | `http_post(url, body) -> resp` | `http://` または `https://` へ POST リクエストを送信 |
| `http_resp_status` | `http_resp_status(resp) -> code` | HTTP ステータスコード（例: `200`）を取得 |
| `http_resp_body` | `http_resp_body(resp) -> str` | レスポンスボディ文字列を取得 |
| `http_close` | `http_close(handle)` | サーバーまたはレスポンスハンドルをクローズ |

### 実行可能な HTTP サーバー + クライアント + JSON サンプル

別スレッドでローカル HTTP サーバーを起動し、JSON ペイロードを返却させてメインスレッドから `http_get` と `json_parse` で検証する自己完結型の例です。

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

> **HTTPS (TLS) ＆ ランタイム強化（`v1.2.7–v1.2.8`）:** `http_get("https://example.com/")` や `http_post("https://...", body)` を呼ぶと、ランタイムが実行時にシステムの `libssl.so` を `dlopen` で動的ロードして TLS ハンドシェイクを行い、`SSL_VERIFY_PEER` および `SSL_set1_host` による厳格な証明書・ホスト名検証を強制します（OpenSSL 開発パッケージや静的リンクは不要です）。また、`pthread` の共有状態は C11 `_Atomic` により同期されます。
