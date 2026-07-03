# fastapi-cancellable

[![PyPI version](https://img.shields.io/pypi/v/fastapi-cancellable.svg)](https://pypi.org/project/fastapi-cancellable/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python versions](https://img.shields.io/pypi/pyversions/fastapi-cancellable.svg)](https://pypi.org/project/fastapi-cancellable/)

**Cancel a FastAPI request handler automatically when the client disconnects — no manual polling required.**

If a client closes the tab, loses connection, or cancels a fetch mid-request, your handler keeps running to completion by default. For long-running work — LLM calls, slow DB queries, external API calls — that means doing (and often paying for) work nobody will ever read.

`fastapi-cancellable` cancels that work the moment the disconnect happens, instead of leaving you to poll `request.is_disconnected()` in a loop.

## Install

```bash
pip install fastapi-cancellable
```

Requires Python 3.9+, FastAPI/Starlette, and `anyio` (installed automatically as a dependency).

## Quick start

### GET / no request body

```python
from fastapi import FastAPI, Request
from fastapi_cancellable import cancel_on_disconnect, ClientDisconnected

app = FastAPI()

@app.get("/generate")
async def generate(request: Request):
    try:
        async with cancel_on_disconnect(request):
            result = await slow_llm_call()
    except ClientDisconnected:
        return  # client left, nothing to send back
    return result
```

### POST / PUT / PATCH / DELETE (has a request body)

Read the body **before** entering the cancellable scope — see [Why the body-read requirement](#why-the-body-read-requirement) for why this matters.

```python
from fastapi import FastAPI, Request
from fastapi_cancellable import cancel_on_disconnect, ClientDisconnected

app = FastAPI()

@app.post("/generate")
async def generate(request: Request):
    payload = await request.json()  # read the body first
    try:
        async with cancel_on_disconnect(request):  # auto-detected as safe now
            result = await slow_llm_call(payload)
    except ClientDisconnected:
        return
    return result
```

### As a dependency

```python
from fastapi import FastAPI, Depends
from fastapi_cancellable import CancelOnDisconnect, ClientDisconnected

app = FastAPI()

@app.get("/generate")
async def generate(cancel: CancelOnDisconnect = Depends(CancelOnDisconnect)):
    try:
        async with cancel.scope():
            result = await slow_llm_call()
    except ClientDisconnected:
        return
    return result
```

## API

| Export | What it is |
|---|---|
| `cancel_on_disconnect(request, *, body_already_read=None)` | Async context manager. Cancels the enclosed code on client disconnect. |
| `CancelOnDisconnect` | FastAPI-dependency-friendly wrapper exposing `.scope()`. |
| `ClientDisconnected` | Raised after the block is cut short by a disconnect. Catch this. |
| `UnsafeCancellationScope` | Raised up front if a body-bearing request's body hasn't been read yet. |

## Why the body-read requirement

In ASGI, both the request body (`http.request` messages) and the disconnect signal (`http.disconnect`) travel over the same `receive()` channel. The disconnect watcher in this package calls `receive()` in a background task; if your handler *also* reads the body at the same time, whichever call reaches a given message first "wins" it — so the watcher can accidentally steal a body chunk your handler still needed, causing a hang or a truncated body.

This only affects methods that can carry a body (POST/PUT/PATCH/DELETE). To stay safe by default, `cancel_on_disconnect()` raises `UnsafeCancellationScope` on those methods unless it can confirm the body was already fully read — either auto-detected, or via `body_already_read=True` if you're certain.

## Why `ClientDisconnected` instead of a bare `CancelledError`

`anyio`'s task-group cancel scope absorbs a cancellation it triggered itself — intentional anyio behavior, the same mechanism `move_on_after()` timeouts use. That means nothing propagates out of the `async with` block automatically, even though the work inside was cut short. Left unhandled, code after the block would keep running with whatever partial state existed at cancellation time.

`cancel_on_disconnect()` tracks whether the cutoff was disconnect-caused and raises `ClientDisconnected` afterward — a clear, catchable signal instead of silent partial execution.

## Other caveats

- Uses the raw ASGI `receive()` callable to detect `http.disconnect`. Not officially public API, but stable in practice with uvicorn + Starlette. Verify behavior if you're behind a proxy or a non-standard ASGI server.
- For `StreamingResponse`, Starlette already cancels the generator on disconnect automatically — you don't need this package for that case. This package targets **regular (non-streaming) handlers**, where no such behavior exists today.
- If work needs to survive a disconnect intentionally (e.g. saving partial results), don't wrap it, or use `asyncio.shield()` around that specific step inside the block.

## Prior art

This pattern has been independently rediscovered several times in the FastAPI community. This package exists so people stop rewriting it from scratch:

- [fastapi/fastapi#3766](https://github.com/fastapi/fastapi/issues/3766)
- [fastapi/fastapi#8805](https://github.com/fastapi/fastapi/discussions/8805)
- [fastapi/fastapi#11360](https://github.com/fastapi/fastapi/discussions/11360) — the middleware pattern this package's core implementation is based on

There's ongoing discussion about whether this belongs in FastAPI core. If/when that lands, this package will either become a thin compatibility shim or point users to the built-in version.

## Roadmap

- [ ] Proxy `receive()` at the middleware/route level so POST/PUT/PATCH bodies and disconnect-watching can coexist without requiring the body be read first
- [ ] Redis-backed distributed cancellation (multi-worker deployments)
- [ ] Optional integration helpers for LangChain / LangGraph runs
- [ ] Benchmark vs. the polling approach
- [ ] Support for cancelling background tasks tied to a request

## Contributing

Issues and PRs welcome. See the repo for the test suite and open roadmap items.

## License

MIT