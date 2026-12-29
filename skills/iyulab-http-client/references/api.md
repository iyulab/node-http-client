# API Reference

## HttpClientConfig

All fields are optional. Used at construction and can be overridden per-request.

| Field | Type | Description |
|---|---|---|
| `baseUrl` | `string` | Prefix applied to all relative `path` values |
| `headers` | `HeadersInit` | Default headers merged with per-request headers (request wins) |
| `credentials` | `'include' \| 'omit' \| 'same-origin'` | Cookie/auth credential policy |
| `mode` | `'cors' \| 'same-origin' \| 'no-cors' \| 'navigate'` | CORS mode |
| `cache` | `RequestCache` | Browser cache policy (`'default'`, `'no-store'`, etc.) |
| `timeout` | `number` | Max request duration in ms, **including reading the body** (`json()`, `text()`, `stream()`…); triggers `CanceledError`. Does not cancel a `CancelToken` you passed |
| `keepalive` | `boolean` | Keep request alive during page unload (not effective for `upload`) |
| `fetch` | `(input: string, init: RequestInit) => Promise<Response>` | Sends the request instead of the global `fetch`. Gets the complete address; cancellation is `init.signal`. Not used by `upload` (XHR) and `download` (a link) |

The `onRequest`/`onResponse`/`onError` hooks were removed in 0.13.0 — use `interceptors` (below).

## HttpClient Methods

```ts
class HttpClient {
  constructor(config: HttpClientConfig)

  readonly interceptors: { request: RequestInterceptors; response: ResponseInterceptors }

  head(url: string, options?: CancelToken | RequestOptions): Promise<HttpResponse>
  get(url: string, options?: CancelToken | RequestOptions): Promise<HttpResponse>
  post(url: string, body: unknown, options?: CancelToken | RequestOptions): Promise<HttpResponse>
  put(url: string, body: unknown, options?: CancelToken | RequestOptions): Promise<HttpResponse>
  patch(url: string, body: unknown, options?: CancelToken | RequestOptions): Promise<HttpResponse>
  delete(url: string, options?: CancelToken | RequestOptions): Promise<HttpResponse>

  send(request: HttpRequest, token?: CancelToken): Promise<HttpResponse>
  upload(request: HttpUploadRequest, token?: CancelToken): AsyncGenerator<FileUploadResponse>
  download(request: HttpDownloadRequest): void
}
```

### `RequestOptions` — per-request headers and an `AbortSignal`

```ts
interface RequestOptions {
  headers?: HeadersInit       // this request only, over the client's default headers (e.g. If-Match)
  signal?: AbortSignal        // standard cancellation, like fetch's signal
  cancelToken?: CancelToken   // the existing token
}
```

Pass it where a `CancelToken` used to go; a bare token still works. An aborted `signal` rejects the
request with `CanceledError` (the reason is `signal.reason`). `send(request)` takes the same
`signal` on `HttpRequest`.

## Interceptors (`client.interceptors`)

`interceptors.request` applies to `send()` (and the `get`/`post`/`put`/`patch`/`delete`/`head` shorthands built on it) and to `upload()`. `interceptors.response` applies to `upload()` too — `onResolved` runs on `xhr.onload` (any status, mirroring why `fetch()` doesn't reject on 4xx/5xx) and `onRejected` runs on network-level failure (`onerror`/`ontimeout`/`onabort`, same as `send()`'s catch). The final response's status decides the stream's `success`/`failure` event either way. With no interceptors registered, `upload()` behaves exactly as before. Neither applies to `download()`.

```ts
interface RequestInterceptors {
  use(onResolved?: (config: RequestConfig) => RequestConfig | Promise<RequestConfig>, onRejected?: (error: any) => any): number; // returns id
  eject(id: number): void;
}

interface ResponseInterceptors {
  use(
    onResolved?: (res: HttpResponse, config: RequestConfig) => HttpResponse | Promise<HttpResponse>,
    onRejected?: (error: any, config: RequestConfig) => HttpResponse | Promise<HttpResponse>,
  ): number; // returns id
  eject(id: number): void;
}
```

- **`interceptors.request.use(onResolved, onRejected?)`**
  Runs *before* the URL is built — mutating `config.path`/`config.query`/`config.baseUrl` is reflected in the final URL. `config.headers` is the already-merged `Headers` instance.
  A query string written in the URL (`client.get('/items?$top=5')`, or a server-issued next link) is parsed into `config.query` for the interceptor to read, and **sent exactly as written** as long as the interceptor leaves those parameters unchanged. Change them and the query is rebuilt from `config.query` (form encoding).

- **`interceptors.response.use(onResolved, onRejected?)`**
  `onResolved(res, config)` runs after a successful `fetch()` (any HTTP status, since fetch doesn't reject on 4xx/5xx). Use `config` to retry by status code, e.g. refresh a token on 401 then `return client.send(config)`.
  `onRejected(error, config)` — mirrors `onResolved`'s shape — runs on fetch-level failure (network error, timeout/abort). Returning a value recovers the pipeline (`send()` resolves with it); re-throwing propagates the failure. Failures caused by a `CancelToken` are normalized to `CanceledError` before reaching this handler, so `error instanceof CanceledError` reliably distinguishes "the caller cancelled this" from a genuine network failure — the handler decides what to do with that information (e.g. skip retrying), nothing is forced.

```ts
client.interceptors.request.use((req) => {
  req.headers.set('Authorization', `Bearer ${getToken()}`);
  return req;
});

client.interceptors.response.use(async (res, config) => {
  if (res.status === 401) {
    await refreshToken();
    config.headers.set('Authorization', `Bearer ${getToken()}`);
    return client.send(config);
  }
  return res;
});
```

### Body serialization in `send` / shorthand methods

| `body` value | Auto `Content-Type` |
|---|---|
| `string`, `number`, `boolean` | `text/plain;charset=UTF-8` |
| plain object / array | `application/json;charset=UTF-8` + JSON.stringify |
| `Blob` | `blob.type` or `application/octet-stream` |
| `ArrayBuffer` / TypedArray | `application/octet-stream` |
| `URLSearchParams` | `application/x-www-form-urlencoded;charset=UTF-8` |
| `FormData`, `ReadableStream` | Browser-managed (not set by the client) |

An explicit `Content-Type` in the headers takes precedence, with one exception: a `FormData` body never carries one.
Its `Content-Type` includes a `boundary` that only the platform can choose, so a value from the instance default headers,
the request headers or an interceptor is dropped. Only a plain object or array is serialized as JSON — a `Blob`,
`ArrayBuffer`, `URLSearchParams` or `FormData` is sent as itself even when the header says `application/json`.
A default `Content-Type: application/json` on the instance is therefore safe but unnecessary: object bodies are
detected as JSON anyway.

## HttpResponse

```ts
class HttpResponse {
  ok: boolean          // true if status 200-299
  status: number
  statusText: string
  url: string
  headers: Headers
  redirected: boolean
  body: ReadableStream<Uint8Array> | null

  json<T>(): Promise<T>
  text(): Promise<string>
  blob(): Promise<Blob>
  arrayBuffer(): Promise<ArrayBuffer>
  bytes(): Promise<Uint8Array>
  formData(): Promise<FormData>

  stream(options: StreamOptions): AsyncGenerator<StreamResponse>  // { format, decoder?, idleTimeout? }
  streamAsSse(): AsyncGenerator<SseStreamResponse>
  streamAsJson(): AsyncGenerator<JsonStreamResponse>
  streamAsText(): AsyncGenerator<TextStreamResponse>
}
```

## CancelToken

```ts
class CancelToken {
  signal: AbortSignal      // compatible with fetch / EventSource
  isCancelled: boolean

  cancel(reason?: any): void          // cancel the request
  register(cb: (reason?) => void): void  // called when canceled
}
```

## CanceledError

Extends `Error`. `name` is always `"CanceledError"`.  
Thrown when:
- `token.cancel()` is called explicitly
- `timeout` on `HttpClient` / `HttpRequest` is exceeded — while waiting for the response or while reading its body
- `stream({ idleTimeout })` sees no chunk within that time

```ts
try {
  await client.get('/api', token);
} catch (e) {
  if (e instanceof CanceledError) { /* canceled or timed out */ }
}
```

## IncompleteResponseError

Extends `TypeError` (so `instanceof TypeError` still matches). `name` is `"IncompleteResponseError"`, `cause`
is the runtime's original error. Thrown by `json()`, `text()`, `arrayBuffer()`, `bytes()`, `blob()` and
`stream()` when the connection closes after the headers and before the body is complete. Not thrown for
cancellation or timeouts (`CanceledError`), a JSON parse error (`SyntaxError`), reading a body twice, or
`formData()` (whose `TypeError` can also mean "not form data"). A failure before any response arrives
(refused connection, DNS) is still the runtime's own `TypeError`.

```ts
try {
  for await (const ev of res.stream({ format: 'sse' })) render(ev);
} catch (e) {
  if (e instanceof IncompleteResponseError) { /* connection dropped mid-response */ }
}
```

## HttpRequest

Per-request override of `HttpClientConfig`, passed to `send()` (and built internally by the `get`/`post`/`put`/`patch`/`delete`/`head` shorthands).

```ts
interface HttpRequest extends HttpClientConfig {
  method: HttpMethod;
  path?: string;
  query?: Record<string, string | string[]>;
  body?: unknown;
  signal?: AbortSignal;   // standard cancellation for this request
}
```

Inherits `baseUrl`, `headers` (`HeadersInit` — plain object, `Headers` instance, or tuple array all accepted; request-level headers override instance defaults per key), `credentials`, `mode`, `cache`, `timeout`, `keepalive`, `fetch` from `HttpClientConfig`. `CancelToken` is a separate argument to `send()`/`get()`/etc., not a field on the request object; the standard `signal` is a field.

## HttpDownloadRequest

Triggers a browser `<a>` download — no response object returned.

```ts
interface HttpDownloadRequest {
  baseUrl?: string;
  path?: string;
  query?: Record<string, string | string[]>;
}

client.download({ path: '/export/data.csv', query: { format: 'csv' } });
```
