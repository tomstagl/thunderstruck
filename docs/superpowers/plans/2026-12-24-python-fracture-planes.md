# Python fracture planes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give Python detectors for S27, S28 and S29 and three seed planes, `python-async-web`, `python-django` and `python-celery`, selected by the project's declared runtime dependencies.

**Architecture:** Three `module` handlers in `scripts/detectors/python_ast.py` read a file's syntax tree. `scripts/py_requirements.py` names the packages a manifest declares, and a new `python_dependency` detect rule in `scripts/fracture_planes.py` selects a plane by them. The planes are data under `planes/`.

**Tech Stack:** Python 3.11 stdlib (`ast`, `tomllib`, `configparser`), pyyaml, pytest, uv.

**Spec:** [`docs/superpowers/specs/2026-12-24-python-fracture-planes-design.md`](../specs/2026-12-24-python-fracture-planes-design.md)
**Ticket:** #160. Tasks name the `AC-n` they satisfy; the criteria are in the ticket.

The code below was run on `main` at `16852970873f41e6cc7f245d094dc8e70020b68e` (0.21.0), where the full suite passed with it. It is a tested starting point, not a reason to skip the failing-test step.

## Global Constraints

- Nothing scanned is executed: `ast.parse` only, never `compile`, `exec`, `eval` or an import (`tests/test_no_execution.py`).
- A handler never raises and returns `[(line, note), ...]`.
- `scripts/py_requirements.py` imports the stdlib only. `scripts/guardrail.py` imports neither new module.
- A rubric section is at most 700 characters and `## General` at most 800, with no heading or fence inside.
- Do not read `docs/calibration/correctness/trigger-dev/labels.json` or `review.md`, and do not change a rubric because of a Celery label (AC-7).
- Do not change `VALIDATION_RULES`, ranking, or `planes/java-spring/`.
- `git add` new files **before** running the full suite: `tests/test_fix_guidance.py` reads the tracked tree and fails on an untracked script.
- Stage explicit paths. Never `git add tests/`.
- `PYTEST` means `uv run --with pytest --with pyyaml --with lizard pytest`. The full suite is the first command under *Commands* in `CLAUDE.md`.

## Review Focus

Most likely first; each has its test in the task named.

1. A framework named only in an extra, a dev group, a docs requirements file or a README selects nothing. Tasks 4 and 5.
2. A blocking function handed to `asyncio.to_thread` or defined in a nested `def` is not a lead. Task 1.
3. A Python 2 file, a null byte or 5,000 nested parentheses gives no hits and no exception. Task 1.
4. A requirements file made by `pip-compile` or `uv pip compile` counts only what the project asked for. Task 4.
5. A `pyproject.toml` over 64 KiB still selects; one over 1 MiB warns. Task 5.
6. A lock made in the same call, a semaphore, and a manager's own `.lock(id)` are not leads. Task 2.

## File structure

| File | Responsibility |
|---|---|
| `scripts/detectors/python_ast.py` (create) | The S27, S28 and S29 handlers. |
| `scripts/py_requirements.py` (create) | Which packages a manifest declares. |
| `scripts/fracture_planes.py`, `scripts/gen_plane_docs.py` (modify) | The `python_dependency` rule: parse, match, print. |
| `scripts/detectors/modules.py`, `catalog/stability.yaml` (modify) | Name the handlers. |
| `planes/python-{async-web,django,celery}/` (create) | Rubrics and cells. |
| `tests/…` (create) | Samples, handler, manifest and plane tests. |
| `docs/calibration/python.md` (modify) | The judged hits. |

---

### Task 0: Preconditions

**Files:** none.

- [ ] **Step 1:** Confirm #160 has no "DRAFT" in its title and that its `AC-n` match those named below.
- [ ] **Step 2:** Run the full suite on a clean `main`. Expected: all pass. Record the counts for Task 8.
- [ ] **Step 3:** Confirm no Python detector exists yet for S27, S28 or S29, and that `RULE_KEYS` in `scripts/fracture_planes.py` is still `("file", "contains")`. If either changed, stop: the spec needs an amendment.

---

### Task 1: S27, a blocking call on the event loop (AC-3)

**Files:**
- Create: `scripts/detectors/python_ast.py`, `tests/detectors/test_python_ast_detectors.py`, `tests/detectors/samples/S27/python/*.py`
- Modify: `scripts/detectors/modules.py`, `catalog/stability.yaml`

**Interfaces:**
- Consumes: `DetectorContext` (`raw_text`, `code_text`), and the `module` detector kind, which looks a handler up by name in `modules`.
- Produces: `s27_blocking_in_async(ctx) -> list[tuple[int, str]]`, and for Tasks 2 and 3 the helpers `_parse`, `_imports`, `_dotted`, `_resolve`, `_body`, `_functions`, `_kwarg`, `_client_names`, `_blocking`.

- [ ] **Step 1: Write the samples and the handler tests.** In the test file set `PATTERNS = ["S27"]` for now; Tasks 2 and 3 add theirs.

`tests/detectors/samples/S27/python/negative.py`:

````python
import asyncio
import time

import httpx
import requests
from starlette.concurrency import run_in_threadpool


async def offloaded(url: str):
    return await asyncio.to_thread(requests.get, url, timeout=5)


async def pooled(url: str):
    return await run_in_threadpool(requests.get, url, timeout=5)


async def native(url: str):
    async with httpx.AsyncClient(timeout=5) as client:
        await asyncio.sleep(1)
        return await client.get(url)


def sync_endpoint(url: str):
    # FastAPI runs a plain `def` endpoint in its thread pool
    time.sleep(0.1)
    return requests.get(url, timeout=5)
````

`tests/detectors/samples/S27/python/negative_nested_function.py`:

````python
import asyncio
import time

import requests


async def handler(url: str):
    def fetch():
        time.sleep(0.1)
        return requests.get(url, timeout=5)

    loop = asyncio.get_running_loop()
    body = await loop.run_in_executor(None, fetch)
    other = await loop.run_in_executor(None, lambda: requests.get(url, timeout=5))
    return body, other
````

`tests/detectors/samples/S27/python/negative_same_names.py`:

````python
from app import requests_store as requests
from app.clock import time


async def handler(store, key):
    time.sleep(1)
    client = store.connect()
    client.get(key)
    return requests.get(key)
````

`tests/detectors/samples/S27/python/positive.py`:

````python
import subprocess
import time

import requests
from fastapi import APIRouter

router = APIRouter()


@router.get("/callback")
async def callback(code: str):
    response = requests.post("https://auth.example.com/token", data={"code": code}, timeout=5)
    return response.json()


async def clone(url: str, target: str):
    subprocess.run(["git", "clone", "--", url, target], timeout=120)
    time.sleep(1)


async def with_session(url: str):
    with requests.Session() as client:
        return client.get(url, timeout=5).json()
````

`tests/detectors/samples/S27/python/positive_sync_orm_query.py`:

````python
from app.models import Order
from app.database import SessionLocal


async def read_order(order_id: int):
    session = SessionLocal()
    return session.query(Order).filter_by(id=order_id).first()
````

`tests/detectors/test_python_ast_detectors.py`:

````python
"""#160: the syntax-tree detectors never raise, and stay fast."""

from __future__ import annotations

import time

import pytest

from detectors import run_detectors

PATTERNS = ["S27", "S28", "S29"]


@pytest.mark.parametrize("text", [
    "async def f():\n    print 'python 2'\n", "async def f(:\n", "async def f():\n    x = '\x00'\n",
    "\ufeffimport time\nx = 1\n", "", "async def f():\n    return " + "(" * 5000 + ")" * 5000 + "\n",
    "lock = 1\nx = " + "-" * 20000 + "1\n",
])
def test_a_file_that_does_not_parse_has_no_hits(catalog, text):
    assert run_detectors(catalog, "src/a.py", text, "python", pattern_ids=PATTERNS) == []


def test_a_scanned_files_syntax_warning_is_not_ours(catalog, recwarn):
    run_detectors(catalog, "src/a.py", "async def f():\n    return '\\d' is 1\n", "python", pattern_ids=PATTERNS)
    assert not recwarn.list


def test_hits_carry_the_line_of_the_call(catalog):
    text = "import time\n\n\nasync def f():\n    x = 1\n    time.sleep(x)\n"
    hits = run_detectors(catalog, "src/a.py", text, "python", pattern_ids=PATTERNS)
    assert [(h.ref, h.snippet) for h in hits] == [("S27@src/a.py:6", "time.sleep(x)")]


def test_a_large_file_is_fast(catalog):
    body = "".join(f"async def f{n}(client):\n    async with lock:\n        for row in M.objects.all():\n"
                   f"            await client.get(row.a.b.c({n}))\n\n" for n in range(1000))
    start = time.process_time()
    run_detectors(catalog, "src/a.py", "import asyncio\nlock = asyncio.Lock()\n" + body, "python",
                  pattern_ids=PATTERNS)
    assert time.process_time() - start < 5  # CPU time: a loaded machine must not fail it
````

- [ ] **Step 2:** Run `PYTEST tests/detectors -k "S27-python or python_ast" -q`. Expected: the positive samples and `test_hits_carry_the_line_of_the_call` FAIL with no hit.
- [ ] **Step 3: Write the module.** `scripts/detectors/python_ast.py`:

````python
"""Python detectors that need the syntax tree: S27, S28 and S29 (#160).

"Is this call directly inside an `async def`?" and "does this `with lock:`
contain an `await`?" are questions about structure, which a line window gets
wrong in both directions. `ast.parse` reads the scanned file as text; nothing
in it is imported, compiled or run.

Every handler returns [(line, note), ...] and never raises. A file that does
not parse (Python 2, a template, syntax newer than this interpreter) has no
hits.
"""

from __future__ import annotations

import ast
import re
import warnings
from typing import Iterator

Result = list[tuple[int, str]]

_FUNCS = (ast.FunctionDef, ast.AsyncFunctionDef, ast.Lambda)
_SCOPES = _FUNCS + (ast.ClassDef,)


def _parse(ctx) -> ast.Module | None:
    """The file's tree, parsed once per context: three handlers share it."""
    if not hasattr(ctx, "_py_tree"):
        try:
            with warnings.catch_warnings():
                warnings.simplefilter("ignore")  # the scanned file's own SyntaxWarnings
                ctx._py_tree = ast.parse(ctx.raw_text.lstrip("\ufeff"))
        except (SyntaxError, ValueError, RecursionError, MemoryError):
            ctx._py_tree = None
    return ctx._py_tree


def _imports(tree: ast.Module) -> dict[str, str]:
    """Local name -> dotted name, for every import anywhere in the file."""
    names: dict[str, str] = {}
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for a in node.names:
                if a.asname:
                    names[a.asname] = a.name
                else:
                    names[a.name.split(".")[0]] = a.name.split(".")[0]
        elif isinstance(node, ast.ImportFrom) and node.module and not node.level:
            for a in node.names:
                names[a.asname or a.name] = f"{node.module}.{a.name}"
    return names


def _dotted(node: ast.AST) -> str | None:
    """`a.b.c` as written, or None for anything but a chain of names."""
    parts: list[str] = []
    while isinstance(node, ast.Attribute):
        parts.append(node.attr)
        node = node.value
    if not isinstance(node, ast.Name):
        return None
    parts.append(node.id)
    return ".".join(reversed(parts))


def _resolve(node: ast.AST, names: dict[str, str]) -> str | None:
    """The dotted name through the file's imports; None when its root is not imported."""
    dotted = _dotted(node)
    if dotted is None:
        return None
    root, _, rest = dotted.partition(".")
    if root not in names:
        return None
    return names[root] + ("." + rest if rest else "")


def _own(node: ast.AST) -> Iterator[ast.AST]:
    """Every node that runs as part of `node`'s body, in source order: not the
    inside of a nested def, lambda or class, which runs when called."""
    for child in ast.iter_child_nodes(node):
        yield child
        if not isinstance(child, _SCOPES):
            yield from _own(child)


def _body(stmts: list[ast.stmt]) -> Iterator[ast.AST]:
    for s in stmts:
        yield s
        if not isinstance(s, _SCOPES):
            yield from _own(s)


def _functions(tree: ast.Module, kinds=(ast.FunctionDef, ast.AsyncFunctionDef)):
    return [n for n in ast.walk(tree) if isinstance(n, kinds)]


def _kwarg(call: ast.Call, *names: str) -> bool:
    """A keyword of one of these names, or `**kwargs`, which could carry it."""
    return any(k.arg is None or k.arg in names for k in call.keywords)


# --------------------------------------------------------------------------
# S27 — blocking calls on the event loop
# --------------------------------------------------------------------------

_HTTP_VERBS = "get|post|put|patch|delete|head|options|request"
BLOCKING = re.compile(
    rf"(?:time\.sleep"
    rf"|requests\.(?:{_HTTP_VERBS})"
    rf"|httpx\.(?:{_HTTP_VERBS}|stream)"
    rf"|urllib\.request\.(?:urlopen|urlretrieve)"
    rf"|subprocess\.(?:run|call|check_call|check_output|getoutput|getstatusoutput)"
    rf"|os\.system"
    rf"|(?:psycopg2|pymysql|MySQLdb|mysql\.connector)\.connect"
    rf"|smtplib\.SMTP(?:_SSL)?"
    rf"|socket\.(?:create_connection|getaddrinfo|gethostbyname))\Z")
# A client object made in the same function, and the calls on it that block.
SYNC_CLIENT = re.compile(
    r"(?:requests\.(?:Session|session)|httpx\.Client"
    r"|(?:psycopg2|pymysql|MySQLdb|mysql\.connector)\.connect)\Z")
CLIENT_CALLS = frozenset(
    "get post put patch delete head options request send execute executemany commit".split())
# `AsyncSession` has no `.query`, so a chain that starts at one and ends in one
# of these is SQLAlchemy's synchronous Session.
QUERY_ENDS = frozenset("all first one one_or_none scalar count delete update".split())


def _client_names(nodes: list[ast.AST], names: dict[str, str]) -> set[str]:
    """Local variables bound to a synchronous client in these nodes."""
    out: set[str] = set()
    for n in nodes:
        pairs: list[tuple[ast.AST, ast.AST]] = []
        if isinstance(n, ast.Assign):
            pairs = [(t, n.value) for t in n.targets]
        elif isinstance(n, ast.With):
            pairs = [(i.optional_vars, i.context_expr) for i in n.items if i.optional_vars]
        for target, value in pairs:
            if isinstance(target, ast.Name) and isinstance(value, ast.Call) \
                    and SYNC_CLIENT.match(_resolve(value.func, names) or ""):
                out.add(target.id)
    return out


def _sync_query(call: ast.Call) -> bool:
    if not isinstance(call.func, ast.Attribute) or call.func.attr not in QUERY_ENDS:
        return False
    node: ast.AST = call.func.value
    while isinstance(node, (ast.Call, ast.Attribute)):
        if isinstance(node, ast.Call) and isinstance(node.func, ast.Attribute) \
                and node.func.attr == "query" and node.args:
            receiver = _dotted(node.func.value) or ""
            return bool(re.search(r"(?i)(?:^|[._])(?:db|session)\w*\Z", receiver))
        node = node.func if isinstance(node, ast.Call) else node.value
    return False


def _blocking(call: ast.Call, names: dict[str, str], clients: set[str]) -> str | None:
    """What this call blocks on, or None."""
    full = _resolve(call.func, names)
    if full and BLOCKING.match(full):
        return full
    if isinstance(call.func, ast.Attribute) and isinstance(call.func.value, ast.Name) \
            and call.func.value.id in clients and call.func.attr in CLIENT_CALLS:
        return f"{call.func.value.id}.{call.func.attr}"
    return None


def s27_blocking_in_async(ctx) -> Result:
    """A blocking call that runs directly in an `async def`.

    A call in a nested `def` or lambda is not one: that is how work is handed
    to `asyncio.to_thread`, `run_in_executor` or `run_in_threadpool`, which
    take the function itself and never appear as a call here.
    """
    if "async def" not in ctx.raw_text or (tree := _parse(ctx)) is None:
        return []
    names = _imports(tree)
    out: Result = []
    for fn in _functions(tree, ast.AsyncFunctionDef):
        nodes = list(_body(fn.body))
        awaited = {id(n.value) for n in nodes if isinstance(n, ast.Await)}
        clients = _client_names(nodes, names)
        for n in nodes:
            if not isinstance(n, ast.Call) or id(n) in awaited:
                continue
            what = _blocking(n, names, clients)
            if what is None and _sync_query(n):
                what = "a synchronous SQLAlchemy query"
            if what:
                out.append((n.lineno, f"{what} runs on the event loop inside `async def {fn.name}` "
                                      "— every other coroutine waits until it returns"))
    return sorted(set(out))
````

In `scripts/detectors/modules.py`, after `from typing import Callable`:

```python
from .python_ast import s27_blocking_in_async  # noqa: F401  (named by the catalog's `handler:`)
```

In `catalog/stability.yaml`, under S27's `detectors:`, before `java:`:

```yaml
      python:
        - id: S27-py-blocking-in-async
          kind: module
          handler: s27_blocking_in_async
          confidence: medium
          note: "blocking call directly inside an async def — starves the event loop"
```

- [ ] **Step 4:** Run the Step 2 command, then `PYTEST tests/detectors tests/test_no_execution.py -q`. Expected: PASS.
- [ ] **Step 5:** Run `uv run scripts/gen_catalog_docs.py` and commit:

```bash
git add scripts/detectors/python_ast.py scripts/detectors/modules.py catalog/stability.yaml tests/detectors/samples/S27/python tests/detectors/test_python_ast_detectors.py skills/stability-catalog/references/patterns.md
git commit -m "Detect a blocking call in a Python coroutine, S27 (#160)"
```

---

### Task 2: S28, a lock held across a slow call (AC-3)

**Files:**
- Create: `tests/detectors/samples/S28/python/*.py`
- Modify: `scripts/detectors/python_ast.py`, `scripts/detectors/modules.py`, `catalog/stability.yaml`, `tests/detectors/test_python_ast_detectors.py` (`PATTERNS` gains `"S28"`)

**Interfaces:**
- Consumes: Task 1's helpers.
- Produces: `s28_lock_held_or_unbounded(ctx) -> list[tuple[int, str]]`.

- [ ] **Step 1: Write the samples.**

`tests/detectors/samples/S28/python/negative.py`:

````python
import asyncio
import threading

import redis
import requests

_lock = threading.Lock()
_alock = asyncio.Lock()
_items = {}
redis_client = redis.Redis(socket_timeout=5)


def remember(key, url):
    body = requests.get(url, timeout=5).json()
    with _lock:
        _items[key] = body


def snapshot():
    _lock.acquire()
    try:
        return dict(_items)
    finally:
        _lock.release()


def timed(url):
    if not _lock.acquire(timeout=2):
        raise TimeoutError
    try:
        return requests.get(url, timeout=5)
    finally:
        _lock.release()


async def refresh(client, url):
    async with _alock:
        async with asyncio.timeout(5):
            return await client.get(url)


def run_once(job):
    with redis_client.lock(f"job:{job.id}", timeout=60):
        job.run()
````

`tests/detectors/samples/S28/python/negative_fresh_lock.py`:

````python
import asyncio
import threading


async def register(table, key):
    lock = threading.Lock()
    lock.acquire()
    table[key] = lock
    await asyncio.sleep(0)
````

`tests/detectors/samples/S28/python/negative_own_lock_method.py`:

````python
import redis

from app.documents import MANAGER


async def update(document_id, change):
    async with MANAGER.lock(document_id):
        await MANAGER.apply(document_id, change)
````

`tests/detectors/samples/S28/python/negative_semaphore.py`:

````python
import asyncio
import threading

import requests

_slots = threading.Semaphore(4)
_aslots = asyncio.Semaphore(4)


def fetch(url):
    with _slots:
        return requests.get(url, timeout=5)


async def afetch(client, url):
    async with _aslots:
        return await client.get(url)
````

`tests/detectors/samples/S28/python/positive.py`:

````python
import threading

import requests

_lock = threading.Lock()


def refresh(url: str):
    with _lock:
        return requests.get(url, timeout=30).json()


def refresh_by_hand(url: str):
    _lock.acquire()
    body = requests.get(url, timeout=30).json()
    _lock.release()
    return body


class Cache:
    def __init__(self):
        self._lock = threading.Lock()

    async def get(self, load):
        with self._lock:
            return await load()
````

`tests/detectors/samples/S28/python/positive_async_lock_across_network.py`:

````python
import asyncio


class Publisher:
    def __init__(self, websocket):
        self._lock = asyncio.Lock()
        self._websocket = websocket

    async def publish(self, message: str):
        async with self._lock:
            await self._websocket.send(message)
````

`tests/detectors/samples/S28/python/positive_redis_lock_no_expiry.py`:

````python
import redis

redis_client = redis.Redis(socket_timeout=5)


def run_once(job):
    with redis_client.lock(f"job:{job.id}"):
        job.run()
````

- [ ] **Step 2:** Run `PYTEST tests/detectors -k "S28-python" -q`. Expected: the three positives FAIL.
- [ ] **Step 3:** Append to `scripts/detectors/python_ast.py`, and add the name to the import in `modules.py`:

````python
# --------------------------------------------------------------------------
# S28 — locks held across a slow call, or never released
# --------------------------------------------------------------------------

# A semaphore is not a lock here: holding one across a call is how a fan-out
# is bounded, which S05 and S08 count as protection.
THREAD_LOCK = re.compile(r"(?:threading|multiprocessing)\.R?Lock\Z")
ASYNC_LOCK = re.compile(r"asyncio\.Lock\Z")
NETWORK_CALLS = frozenset("get post put patch delete head request send fetch execute urlopen".split())
# The receiver must look like the store's client: a document manager's own
# `.lock(id)` wraps one and may set the expiry inside.
LOCK_STORE = re.compile(r"(?i)(?:^|[._])(?:\w*redis\w*|\w*valkey\w*|cache)\Z")
REDIS_IMPORT = re.compile(r"(?:redis|django_redis|django\.core\.cache|aioredis|valkey)(?:\.|\Z)")


def _locks(tree: ast.Module, names: dict[str, str], kind: re.Pattern) -> set[str]:
    """`lock` and `self._lock`, as written, wherever the file assigns one."""
    out: set[str] = set()
    for n in ast.walk(tree):
        if isinstance(n, ast.Assign):
            targets, value = n.targets, n.value
        elif isinstance(n, ast.AnnAssign) and n.value is not None:
            targets, value = [n.target], n.value
        else:
            continue
        if isinstance(value, ast.Call) and kind.match(_resolve(value.func, names) or ""):
            out |= {d for t in targets if (d := _dotted(t))}
    return out


def s28_lock_held_or_unbounded(ctx) -> Result:
    if not re.search(r"\.lock\s*\(|Lock\s*\(", ctx.raw_text) or (tree := _parse(ctx)) is None:
        return []
    names = _imports(tree)
    thread, coop = _locks(tree, names, THREAD_LOCK), _locks(tree, names, ASYNC_LOCK)
    out: Result = []
    for fn in _functions(tree):
        nodes = list(_body(fn.body))
        clients = _client_names(nodes, names)
        # a lock made in this call is not contended yet
        fresh = {t.id for n in nodes if isinstance(n, ast.Assign) for t in n.targets
                 if isinstance(t, ast.Name)}
        held = thread - fresh

        def slow(stmts: list[ast.stmt]) -> tuple[str, int] | None:
            for n in _body(stmts):
                if isinstance(n, (ast.Await, ast.AsyncFor, ast.AsyncWith)):
                    return "an await", n.lineno
                if isinstance(n, ast.Call) and (what := _blocking(n, names, clients)):
                    return what, n.lineno
            return None

        for n in nodes:
            if isinstance(n, ast.With):
                lock = next((d for i in n.items if (d := _dotted(i.context_expr)) in held), None)
                if lock and (hit := slow(n.body)):
                    out.append((n.lineno, f"`{lock}` is a thread lock held across {hit[0]} "
                                          f"(line {hit[1]}) — a slow call makes every other holder wait"))
            elif isinstance(n, ast.AsyncWith):
                lock = next((d for i in n.items if (d := _dotted(i.context_expr)) in coop - fresh), None)
                if lock and (hit := _untimed_network(n.body)):
                    out.append((n.lineno, f"`{lock}` is held across {hit[0]} (line {hit[1]}) with no "
                                          "timeout in sight — one stalled call blocks every waiter"))
        out += _acquire_across_slow(fn, held, names, clients)
        out += _lock_without_expiry(nodes, names)
    return sorted(set(out))


CLIENT_NAME = re.compile(r"(?i)(?:client|session|http|websocket|_ws)\Z")


def _untimed_network(stmts: list[ast.stmt]) -> tuple[str, int] | None:
    """An awaited client call with no `timeout=` and no `asyncio.timeout` block around it."""
    for n in _body(stmts):
        if isinstance(n, ast.AsyncWith) and any(
                "timeout" in (_dotted(getattr(i.context_expr, "func", i.context_expr)) or "").lower()
                for i in n.items):
            return None
        if isinstance(n, ast.Await) and isinstance(n.value, ast.Call) \
                and isinstance(n.value.func, ast.Attribute) and n.value.func.attr in NETWORK_CALLS \
                and CLIENT_NAME.search(_dotted(n.value.func.value) or "") \
                and not _kwarg(n.value, "timeout"):
            return f"`{_dotted(n.value.func) or n.value.func.attr}()`", n.lineno
    return None


def _acquire_across_slow(fn, held: set[str], names, clients) -> Result:
    """`lock.acquire()` with no timeout, then a slow call before `lock.release()`."""
    out: Result = []
    open_: dict[str, int] = {}
    nodes = sorted((n for n in _body(fn.body) if isinstance(n, (ast.Call, ast.Await))),
                   key=lambda n: (n.lineno, n.col_offset))
    for n in nodes:
        what = "an await" if isinstance(n, ast.Await) else _blocking(n, names, clients)
        if isinstance(n, ast.Call) and isinstance(n.func, ast.Attribute):
            lock = _dotted(n.func.value)
            if lock in held and n.func.attr == "acquire":
                if not n.args and not n.keywords:
                    open_[lock] = n.lineno
                continue
            if lock in held and n.func.attr == "release":
                open_.pop(lock, None)
                continue
        if what:
            out += [(line, f"`{lock}.acquire()` has no timeout and is held across {what} "
                           f"(line {n.lineno})") for lock, line in open_.items()]
            open_.clear()
    return out


def _lock_without_expiry(nodes: list[ast.AST], names: dict[str, str]) -> Result:
    """`client.lock("name")` from redis or Django's cache with no expiry."""
    if not any(REDIS_IMPORT.match(v) for v in names.values()):
        return []
    return [(n.lineno, "distributed lock with no expiry — a holder that dies keeps it forever")
            for n in nodes
            if isinstance(n, ast.Call) and isinstance(n.func, ast.Attribute) and n.func.attr == "lock"
            and LOCK_STORE.search(_dotted(n.func.value) or "")
            and len(n.args) == 1 and not _kwarg(n, "timeout", "ttl", "expire", "ex", "px")]
````

In `catalog/stability.yaml`, under S28's `detectors:`, before `java:`:

```yaml
      python:
        - id: S28-py-lock-held-or-unbounded
          kind: module
          handler: s28_lock_held_or_unbounded
          confidence: low
          note: "lock held across a slow call, or a distributed lock with no expiry"
```

- [ ] **Step 4:** Run `PYTEST tests/detectors -q`. Expected: PASS.
- [ ] **Step 5:** Run `uv run scripts/gen_catalog_docs.py` and commit:

```bash
git add scripts/detectors/python_ast.py scripts/detectors/modules.py catalog/stability.yaml tests/detectors/samples/S28/python tests/detectors/test_python_ast_detectors.py skills/stability-catalog/references/patterns.md
git commit -m "Detect a Python lock held across a slow call, S28 (#160)"
```

---

### Task 3: S29, a query per row (AC-3)

**Files:**
- Create: `tests/detectors/samples/S29/python/*.py`
- Modify: as in Task 2 (`PATTERNS` gains `"S29"`)

**Interfaces:**
- Consumes: Task 1's helpers.
- Produces: `s29_query_per_row(ctx) -> list[tuple[int, str]]`.

- [ ] **Step 1: Write the samples.**

`tests/detectors/samples/S29/python/negative.py`:

````python
from django.db.models import Count

from shop.models import Customer


def prefetched():
    return [len(c.order_set.all()) for c in Customer.objects.prefetch_related("order_set")]


def totals():
    out = {}
    for customer in Customer.objects.prefetch_related("order_set"):
        out[customer.id] = [o.id for o in customer.order_set.all()]
    for row in Customer.objects.annotate(orders=Count("order")):
        out[row.id] = row.orders
    for customer in Customer.objects.all():
        out[customer.id] = customer.name.strip()
    return out
````

`tests/detectors/samples/S29/python/negative_json_field.py`:

````python
from chat.models import Conversation


def titles():
    out = []
    for conversation in Conversation.objects.all():
        out.append(conversation.log.get("title"))
    return out
````

`tests/detectors/samples/S29/python/negative_sqlalchemy_eager.py`:

````python
from sqlalchemy.orm import Session, selectinload

from app.models import Dashboard


def tasks(session: Session):
    out = []
    for dashboard in session.query(Dashboard).options(selectinload(Dashboard.charts)).all():
        for chart in dashboard.charts:
            out.append(chart.id)
    return out
````

`tests/detectors/samples/S29/python/positive.py`:

````python
from django.db.models import Sum

from shop.models import Customer


def totals():
    out = {}
    for customer in Customer.objects.filter(active=True):
        out[customer.id] = customer.order_set.filter(paid=True).count()
    return out
````

`tests/detectors/samples/S29/python/positive_sqlalchemy.py`:

````python
from sqlalchemy.orm import Session

from app.models import Dashboard


def tasks(session: Session, ids):
    out = []
    dashboards = session.query(Dashboard).filter(Dashboard.id.in_(ids))
    for dashboard in dashboards:
        for chart in dashboard.charts:
            out.append(chart.id)
    return out
````

- [ ] **Step 2:** Run `PYTEST tests/detectors -k "S29-python" -q`. Expected: the two positives FAIL.
- [ ] **Step 3:** Append to `scripts/detectors/python_ast.py`, and add the name to the import in `modules.py`:

````python
# --------------------------------------------------------------------------
# S29 — a query per row
# --------------------------------------------------------------------------

DJANGO = re.compile(r"django(?:\.|\Z)")
SQLALCHEMY = re.compile(r"(?:sqlalchemy|sqlmodel|flask_sqlalchemy)(?:\.|\Z)")
DJANGO_EAGER = frozenset("select_related prefetch_related values values_list annotate aggregate only".split())
SQLA_EAGER = re.compile(r"\b(?:joinedload|selectinload|subqueryload|contains_eager|immediateload|raiseload)\b")
MANAGER_CALLS = frozenset("all filter exclude count exists first last get order_by values values_list".split())


def _chain(node: ast.AST) -> list[str]:
    """Attribute names along a call chain, outermost last: `A.objects.filter()` -> [A, objects, filter]."""
    out: list[str] = []
    while True:
        if isinstance(node, ast.Call):
            node = node.func
        elif isinstance(node, ast.Subscript):
            node = node.value
        elif isinstance(node, ast.Attribute):
            out.append(node.attr)
            node = node.value
        else:
            break
    if isinstance(node, ast.Name):
        out.append(node.id)
    return out[::-1]


def _row_source(expr: ast.AST, assigned: dict[str, list[ast.AST]], orm: str) -> list[str] | None:
    """The query chain a loop runs over, following one local assignment, or None."""
    chain = _chain(expr)
    if isinstance(expr, ast.Name) and len(assigned.get(expr.id, [])) == 1:
        expr = assigned[expr.id][0]
        chain = _chain(expr)
    if orm == "django":
        return chain if "objects" in chain[1:] else None
    return chain if chain and {"query", "scalars"} & set(chain[1:]) else None


def s29_query_per_row(ctx) -> Result:
    if not re.search(r"\.objects\b|\bquery\b|\bscalars\b", ctx.raw_text) or (tree := _parse(ctx)) is None:
        return []
    names = _imports(tree)
    django = any(DJANGO.match(v) for v in names.values()) or ".objects." in ctx.raw_text
    sqla = any(SQLALCHEMY.match(v) for v in names.values())
    if not django and not sqla:
        return []
    out: Result = []
    for fn in _functions(tree):
        nodes = list(_body(fn.body))
        assigned: dict[str, list[ast.AST]] = {}
        for n in nodes:
            if isinstance(n, ast.Assign):
                for t in n.targets:
                    if isinstance(t, ast.Name):
                        assigned.setdefault(t.id, []).append(n.value)
        for n in nodes:
            if not isinstance(n, (ast.For, ast.AsyncFor)) or not isinstance(n.target, ast.Name):
                continue
            var = n.target.id
            chain = _row_source(n.iter, assigned, "django") if django else None
            if chain is not None:
                if DJANGO_EAGER & set(chain):
                    continue
                hit = _django_relation(n.body, var)
            else:
                chain = _row_source(n.iter, assigned, "sqlalchemy") if sqla else None
                if chain is None or SQLA_EAGER.search(ctx.code_text):
                    continue
                hit = _sqla_relation(n.body, var)
            if hit:
                out.append((n.lineno, f"loop over a query follows `{hit[0]}` on each row (line {hit[1]}) "
                                      "with no eager load — one query becomes N+1"))
    return sorted(set(out))


def _django_relation(stmts: list[ast.stmt], var: str) -> tuple[str, int] | None:
    """`row.items.all()`, `row.item_set.count()`: a related manager, so a query."""
    for n in _body(stmts):
        if isinstance(n, ast.Call) and isinstance(n.func, ast.Attribute) \
                and n.func.attr in MANAGER_CALLS and isinstance(n.func.value, ast.Attribute) \
                and isinstance(n.func.value.value, ast.Name) and n.func.value.value.id == var \
                and not (n.func.attr == "get" and n.args):  # `row.settings.get("k")` reads a dict
            return f"{var}.{n.func.value.attr}.{n.func.attr}()", n.lineno
    return None


def _sqla_relation(stmts: list[ast.stmt], var: str) -> tuple[str, int] | None:
    """`for x in row.items`: iterating an attribute of a mapped row loads the collection."""
    for n in _body(stmts):
        its = [n.iter] if isinstance(n, (ast.For, ast.comprehension)) else []
        for it in its:
            if isinstance(it, ast.Attribute) and isinstance(it.value, ast.Name) and it.value.id == var:
                return f"{var}.{it.attr}", it.lineno
    return None
````

In `catalog/stability.yaml`, under S29's `detectors:`, before `java:`:

```yaml
      python:
        - id: S29-py-query-per-row
          kind: module
          handler: s29_query_per_row
          confidence: medium
          note: "loop over an ORM query loads a relation per row with no eager load"
```

- [ ] **Step 4:** Run `PYTEST tests/detectors -q`. Expected: PASS.
- [ ] **Step 5:** Run `uv run scripts/gen_catalog_docs.py` and commit:

```bash
git add scripts/detectors/python_ast.py scripts/detectors/modules.py catalog/stability.yaml tests/detectors/samples/S29/python tests/detectors/test_python_ast_detectors.py skills/stability-catalog/references/patterns.md
git commit -m "Detect an ORM query per row in Python, S29 (#160)"
```

---

### Task 4: Which packages a manifest declares (AC-1)

**Files:**
- Create: `scripts/py_requirements.py`, `tests/test_py_requirements.py`

**Interfaces:**
- Produces: `is_manifest(path: str) -> bool`, `runtime_dependencies(path: str, text: str) -> set[str]` (normalised names, empty for a file that does not parse), `pep503(name: str) -> str`.

- [ ] **Step 1: Write the failing tests.**

`tests/test_py_requirements.py`:

````python
"""#160: which packages a Python manifest declares as runtime dependencies."""

from __future__ import annotations

import pytest

import py_requirements as r


@pytest.mark.parametrize("path, wanted", [
    ("pyproject.toml", True), ("services/api/pyproject.toml", True), ("setup.cfg", True), ("Pipfile", True),
    ("requirements.txt", True), ("requirements.in", True), ("requirements-prod.txt", True),
    ("requirements/base.txt", True),
    ("requirements/dev.txt", False), ("requirements-test.txt", False), ("dev-requirements.txt", False),
    ("docs/requirements.txt", False), ("examples/app/requirements.txt", False),
    ("latest/requirements.txt", True),  # "test" inside a word is not a test directory
    ("README.md", False), ("poetry.lock", False), ("uv.lock", False),
])
def test_which_files_are_runtime_manifests(path, wanted):
    assert r.is_manifest(path) is wanted


def test_pyproject_reads_dependencies_and_nothing_optional():
    text = ('[project]\nname = "x"\ndependencies = ["FastAPI[standard]>=0.1", "a.b_c ; python_version > \'3\'"]\n'
            '[project.optional-dependencies]\nworker = ["celery"]\n[dependency-groups]\ndev = ["django"]\n')
    assert r.runtime_dependencies("pyproject.toml", text) == {"fastapi", "a-b-c"}


def test_poetry_skips_optional_packages_and_groups():
    text = ('[tool.poetry.dependencies]\npython = "^3.11"\nDjango = "^5"\ncelery = {version = "^5", optional = true}\n'
            '[tool.poetry.group.dev.dependencies]\nfastapi = "*"\n')
    assert r.runtime_dependencies("pyproject.toml", text) == {"django"}


def test_setup_cfg_and_pipfile():
    cfg = "[options]\ninstall_requires =\n    django>=4\n    # celery\n[options.extras_require]\nasync = fastapi\n"
    assert r.runtime_dependencies("setup.cfg", cfg) == {"django"}
    assert r.runtime_dependencies("Pipfile", '[packages]\ncelery = "*"\n[dev-packages]\ndjango = "*"\n') == {"celery"}


def test_a_compiled_file_counts_only_what_the_project_asked_for():
    text = ("aiohttp==3.9 \\\n    --hash=sha256:aa\n    # via openai\n"
            "celery==5.4\n    # via -r requirements.in\n"
            "starlette==0.40  # via fastapi\n"
            "django==5.1\n    # via\n    #   -r base.in\n    #   drf\n"
            "fastapi==0.1\n    # via myapp (pyproject.toml)\n"
            "-r other.txt\n# flask\nplain\n")
    assert r.runtime_dependencies("requirements.txt", text) == {"celery", "django", "fastapi", "plain"}


@pytest.mark.parametrize("path, text", [
    ("pyproject.toml", "[project\n"), ("pyproject.toml", "project = 3\n"),
    ("pyproject.toml", "[project]\ndependencies = 'django'\n"), ("Pipfile", "packages = []\n"),
    ("setup.cfg", "no section\n"), ("requirements.txt", "\x00\ufffd\n==\n"),
])
def test_a_broken_manifest_declares_nothing(path, text):
    assert r.runtime_dependencies(path, text) == set()
````

- [ ] **Step 2:** Run `PYTEST tests/test_py_requirements.py -q`. Expected: FAIL, `ModuleNotFoundError: py_requirements`.
- [ ] **Step 3: Write the module.**

`scripts/py_requirements.py`:

````python
"""The packages a Python manifest declares as runtime dependencies (#160).

`fracture_planes.py` selects a plane by them. An optional extra, a
development group, a test requirements file and a package another package
pulled in are not the project's own stack, so none of them counts.

Stdlib only: `packaging` is not a dependency of `signals.py`. Text in, names
out; nothing is resolved, fetched or executed.
"""

from __future__ import annotations

import configparser
import re
import tomllib

# What select() offers this module, by file name (not path).
_MANIFEST = re.compile(r"(?:pyproject\.toml|setup\.cfg|Pipfile|requirements[\w.-]*\.(?:txt|in))\Z")
_NOT_RUNTIME = re.compile(r"(?i)(?:^|[-_./])(?:dev|develop|development|tests?|testing|docs?|lint|ci|typing|mypy|"
                          r"build|bench|benchmarks?|examples?|optional|extras?)(?=[-_./]|\Z)")
_NAME = re.compile(r"\s*([A-Za-z0-9][A-Za-z0-9._-]*)")


def is_manifest(path: str) -> bool:
    """A tracked path this module reads: `requirements/*.txt` counts, `requirements/dev.txt` does not."""
    directory, _, name = path.rpartition("/")
    listed = directory.rpartition("/")[2] == "requirements" and name.endswith((".txt", ".in"))
    if not listed and not _MANIFEST.match(name):
        return False
    return not (name.endswith((".txt", ".in")) and _NOT_RUNTIME.search(path))


def pep503(name: str) -> str:
    return re.sub(r"[-_.]+", "-", name).lower()


def _names(lines) -> set[str]:
    return {pep503(m.group(1)) for line in lines if isinstance(line, str) and (m := _NAME.match(line))}


def _table(doc, *keys) -> dict:
    for key in keys:
        doc = doc.get(key) if isinstance(doc, dict) else None
    return doc if isinstance(doc, dict) else {}


def _pyproject(text: str) -> set[str]:
    doc = tomllib.loads(text)
    deps = _table(doc, "project").get("dependencies")
    found = _names(deps if isinstance(deps, list) else [])
    for name, spec in _table(doc, "tool", "poetry", "dependencies").items():
        if not (isinstance(spec, dict) and spec.get("optional")):
            found.add(pep503(name))
    return found - {"python"}


def _setup_cfg(text: str) -> set[str]:
    cfg = configparser.RawConfigParser(strict=False)
    cfg.read_string(text)
    return _names(cfg.get("options", "install_requires", fallback="").splitlines())


def _requirements(text: str) -> set[str]:
    """Requirement lines. pip-compile and `uv pip compile` annotate each package
    with what asked for it; one that only other packages asked for is not declared."""
    found: set[str] = set()
    lines = text.splitlines()
    for i, line in enumerate(lines):
        if not line.strip() or line.lstrip().startswith(("#", "-")):
            continue
        via: list[str] = [line.partition("# via")[2]] if "# via" in line else []
        for follow in lines[i + 1:]:
            stripped = follow.strip()
            if stripped.startswith("--hash"):
                continue
            if not follow[:1].isspace() or not stripped.startswith("#"):
                break
            via.append(stripped.lstrip("# ").removeprefix("via"))
        via = [v.strip() for v in via if v.strip()]
        if via and not any(v.startswith(("-r", "-c")) or ".in" in v or "(" in v for v in via):
            continue
        found |= _names([line])
    return found


def runtime_dependencies(path: str, text: str) -> set[str]:
    """Normalised names; empty for a manifest that does not parse."""
    name = path.rpartition("/")[2]
    try:
        if name == "pyproject.toml":
            return _pyproject(text)
        if name == "Pipfile":
            return {pep503(n) for n in _table(tomllib.loads(text), "packages")}
        if name == "setup.cfg":
            return _setup_cfg(text)
        return _requirements(text)
    except (tomllib.TOMLDecodeError, configparser.Error, RecursionError):
        return set()
````

- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit:

```bash
git add scripts/py_requirements.py tests/test_py_requirements.py
git commit -m "Read the runtime dependencies a Python manifest declares (#160)"
```

---

### Task 5: The `python_dependency` rule and the three planes (AC-1, AC-2, AC-4)

The rule and the planes land together: the tests exercise the rule through the planes that ship.

**Files:**
- Create: `planes/python-async-web/`, `planes/python-django/`, `planes/python-celery/` (each `plane.yaml`, `rubric.md`), `tests/test_python_planes.py`
- Modify: `scripts/fracture_planes.py`, `scripts/gen_plane_docs.py`
- Regenerate: `skills/stability-catalog/references/planes.md`

**Interfaces:**
- Consumes: Task 4's three functions.
- Produces: `DetectRule.dependency: str | None`, `MAX_MANIFEST_BYTES`, and `head_reader(repo)`'s reader taking an optional second argument `limit`.

- [ ] **Step 1: Write the failing tests.**

`tests/test_python_planes.py`:

````python
"""#160: the Python planes, and the dependency rule that selects them."""

from __future__ import annotations

import subprocess
import sys

import pytest

import _common as c
import fracture_planes as fp

PYTHON_PLANES = ("python-async-web", "python-celery", "python-django")


@pytest.fixture(scope="module")
def shipped():
    planes, problems = fp.load_planes()
    assert problems == []
    return planes


def _select(planes, files, usable=lambda p: True):
    def read(path, limit=fp.MAX_READ_BYTES):
        return files[path][:limit]
    selected, warnings = fp.select(files, read, planes, usable)
    return {s.plane_id: s.matched_by for s in selected}, warnings


def _project(*deps, extra=""):
    return "[project]\nname = 'x'\ndependencies = [" + ", ".join(f"'{d}'" for d in deps) + "]\n" + extra


@pytest.mark.parametrize("files, wanted", [
    ({"pyproject.toml": _project("fastapi>=0.1")}, {"python-async-web": "pyproject.toml"}),
    ({"requirements.txt": "starlette==1.0\n"}, {"python-async-web": "requirements.txt"}),
    ({"pyproject.toml": _project("Django>=5", "celery[redis]")},
     {"python-celery": "pyproject.toml", "python-django": "pyproject.toml"}),
    ({"services/api/pyproject.toml": _project("fastapi"), "pyproject.toml": _project()},
     {"python-async-web": "services/api/pyproject.toml"}),
])
def test_each_stack_selects_its_plane(shipped, files, wanted):
    assert _select(shipped, files) == (wanted, [])


@pytest.mark.parametrize("files", [
    {"pyproject.toml": _project("requests", extra="[project.optional-dependencies]\nweb = ['fastapi', 'django']\n")},
    {"pyproject.toml": _project("requests", extra="[dependency-groups]\ndev = ['celery']\n")},
    {"pyproject.toml": _project("djangorestframework-stubs", "celery-types", "fastapi-slim")},
    {"README.md": "Works with django, celery and fastapi.\n", "pyproject.toml": _project("requests")},
    {"docs/requirements.txt": "django\n", "requirements-dev.txt": "celery\n"},
    {"pyproject.toml": _project("aiohttp")},  # nearly always the HTTP client
])
def test_near_misses_select_nothing(shipped, files):
    assert _select(shipped, files) == ({}, [])


def test_an_unusable_manifest_is_never_read(shipped):
    assert _select(shipped, {"vendor/pyproject.toml": _project("django")}, lambda p: False) == ({}, [])


def test_a_manifest_past_the_contains_limit_is_still_parsed(shipped):
    text = _project("django", extra="# " + "x" * (fp.MAX_READ_BYTES + 10) + "\n")
    assert _select(shipped, {"pyproject.toml": text})[0] == {"python-django": "pyproject.toml"}


def test_an_oversized_manifest_warns_and_does_not_match(shipped):
    text = _project("django", extra="# " + "é" * fp.MAX_MANIFEST_BYTES + "\n")
    selected, warnings = _select(shipped, {"pyproject.toml": text})
    assert selected == {} and any("python-django: pyproject.toml is over" in w for w in warnings)


def test_the_dependency_rule_caps_its_candidates(shipped):
    files = {f"s{n:02d}/requirements.txt": "requests\n" for n in range(fp.MAX_RULE_FILES + 1)}
    _, warnings = _select(shipped, files)
    assert any("python dependency django had 26 candidates, examined 25" in w for w in warnings)


@pytest.mark.parametrize("rule", ["{python_dependency: Django}", "{python_dependency: ''}",
                                  "{python_dependency: 3}", "{python_dependency: django, file: x}"])
def test_a_malformed_dependency_rule_is_a_load_problem(tmp_path, rule):
    d = tmp_path / "p"
    d.mkdir()
    (d / "plane.yaml").write_text("schema: thunderstruck.plane/v1\nid: p\ntitle: P\nmaturity: seed\n"
                                  f"languages: [python]\ndetect: [{rule}]\n")
    (d / "rubric.md").write_text("## General\n\nx\n")
    planes, problems = fp.load_planes(tmp_path)
    assert planes == {} and "stands alone and is a normalised package name" in problems[0]


def test_every_written_section_has_a_python_detector(shipped, catalog):
    """AC-4: a section for a pattern no detector raises never reaches the investigator."""
    detected = {p["id"] for p in catalog["patterns"] if (p.get("detectors") or {}).get("python")}
    for pid in PYTHON_PLANES:
        assert set(shipped[pid].rubric) <= detected, pid


def test_every_tier_a_pattern_has_a_python_detector_or_a_reasoned_na(shipped, catalog):
    for p in catalog["patterns"]:
        if str(p["tier"]) == "A" and not (p.get("detectors") or {}).get("python"):
            for pid in PYTHON_PLANES:
                assert fp.cell_state(shipped[pid], p["id"]) == "na", (pid, p["id"])


def test_a_manifest_the_scan_filter_admits_is_what_the_rule_reads():
    filters = c.Filters.from_profile({})
    for path in ("pyproject.toml", "requirements.txt", "setup.cfg", "Pipfile", "requirements/base.txt"):
        assert filters.exclusion_reason(path) is None, path
````

- [ ] **Step 2:** Run `PYTEST tests/test_python_planes.py -q`. Expected: FAIL, the planes are missing.
- [ ] **Step 3: Add the rule.**

````diff
diff --git a/scripts/fracture_planes.py b/scripts/fracture_planes.py
index 50fb65c..f5597b7 100644
--- a/scripts/fracture_planes.py
+++ b/scripts/fracture_planes.py
@@ -24,15 +24,18 @@ from pathlib import Path
 from typing import Callable, Iterable, Sequence
 
 import _common as c
+import py_requirements
 
 PLANE_SCHEMA = "thunderstruck.plane/v1"
 MATURITIES = ("seed", "calibrated")
 MAX_RULE_FILES = 25
 MAX_READ_BYTES = 65536
+MAX_MANIFEST_BYTES = 1 << 20  # a manifest is parsed whole or not at all
 
 CELL_STATES = ("na", "planned")
 MANIFEST_KEYS = ("schema", "id", "title", "maturity", "languages", "detect", "supersedes", "cells")
 RULE_KEYS = ("file", "contains")
+DEPENDENCY_KEY = "python_dependency"
 
 _SECTION = re.compile(r"^## (General|S\d+)\s*$")
 
@@ -41,6 +44,7 @@ _SECTION = re.compile(r"^## (General|S\d+)\s*$")
 class DetectRule:
     file: str
     contains: str | None
+    dependency: str | None = None  # a normalised PyPI name; `file` is then ""
 
 
 @dataclass(frozen=True)
@@ -120,6 +124,13 @@ def _parse_manifest(directory: Path) -> dict:
         raise _Problem("plane.yaml", "detect must be a non-empty list")
     detect = []
     for i, rule in enumerate(rules):
+        if isinstance(rule, dict) and DEPENDENCY_KEY in rule:
+            name = rule[DEPENDENCY_KEY]
+            if len(rule) != 1 or not isinstance(name, str) or name != py_requirements.pep503(name) or not name:
+                raise _Problem("plane.yaml", f"detect[{i}] '{DEPENDENCY_KEY}' stands alone and is a "
+                                             "normalised package name")
+            detect.append(DetectRule(file="", contains=None, dependency=name))
+            continue
         if not isinstance(rule, dict) or any(k not in RULE_KEYS for k in rule):
             raise _Problem("plane.yaml", f"detect[{i}] may only have 'file' and 'contains'")
         file = rule.get("file")
@@ -379,16 +390,16 @@ def glob_to_regex(pattern: str) -> re.Pattern[str]:
     return re.compile("".join(out))
 
 
-def head_reader(repo: Path) -> Callable[[str], str | None]:
-    """Read the first MAX_READ_BYTES of a tracked file, or None.
+def head_reader(repo: Path) -> Callable[..., str | None]:
+    """Read the first `limit` bytes (default MAX_READ_BYTES) of a tracked file, or None.
 
     Undecodable bytes are replaced. A path git surrogate-escaped can raise
     UnicodeEncodeError (a ValueError) or FileNotFoundError: both are None.
     """
-    def read(rel: str) -> str | None:
+    def read(rel: str, limit: int = MAX_READ_BYTES) -> str | None:
         try:
             with open(Path(repo) / rel, "rb") as fh:
-                return fh.read(MAX_READ_BYTES).decode("utf-8", errors="replace")
+                return fh.read(limit).decode("utf-8", errors="replace")
         except (OSError, ValueError):
             return None
     return read
@@ -398,11 +409,39 @@ def _depth_order(path: str) -> tuple[int, str]:
     return path.count("/"), path
 
 
+def _match_dependency(plane: Plane, name: str, paths: list[str], read: Callable[..., str | None],
+                      usable: Callable[[str], bool]) -> tuple[str | None, list[str]]:
+    """The first Python manifest that declares `name` as a runtime dependency (#160 spec §3)."""
+    warnings: list[str] = []
+    candidates = [p for p in sorted((p for p in paths if py_requirements.is_manifest(p)), key=_depth_order)
+                  if usable(p)]
+    for path in candidates[:MAX_RULE_FILES]:
+        text = read(path, MAX_MANIFEST_BYTES + 1)
+        if text is None:
+            continue
+        if len(text.encode("utf-8")) > MAX_MANIFEST_BYTES:
+            warnings.append(f"plane {plane.id}: {path} is over {MAX_MANIFEST_BYTES} bytes and was not "
+                            f"read for {name}")
+            continue
+        if name in py_requirements.runtime_dependencies(path, text):
+            return path, warnings
+    if len(candidates) > MAX_RULE_FILES:
+        warnings.append(f"plane {plane.id}: python dependency {name} had {len(candidates)} "
+                        f"candidates, examined {MAX_RULE_FILES}")
+    return None, warnings
+
+
 def _match(plane: Plane, paths: list[str], read: Callable[[str], str | None],
            usable: Callable[[str], bool]) -> tuple[str | None, list[str]]:
     """The first path that matches one of the plane's rules, and warnings."""
     warnings: list[str] = []
     for rule in plane.detect:
+        if rule.dependency is not None:
+            path, rule_warnings = _match_dependency(plane, rule.dependency, paths, read, usable)
+            warnings += rule_warnings
+            if path is not None:
+                return path, warnings
+            continue
         rx = glob_to_regex(rule.file)
         candidates = sorted((p for p in paths if rx.fullmatch(p)), key=_depth_order)
         candidates = [p for p in candidates if usable(p)]
diff --git a/scripts/gen_plane_docs.py b/scripts/gen_plane_docs.py
index 61a7d1e..bd2b0f4 100644
--- a/scripts/gen_plane_docs.py
+++ b/scripts/gen_plane_docs.py
@@ -44,6 +44,8 @@ def cell(catalog: dict, plane: fp.Plane, pattern_id: str) -> str:
 
 
 def _rule(rule: fp.DetectRule) -> str:
+    if rule.dependency is not None:
+        return f"a Python manifest declares `{rule.dependency}` as a runtime dependency"
     return f"`{rule.file}`" + (f" containing `{rule.contains}`" if rule.contains else "")
 
 
````

- [ ] **Step 4: Add the planes.** The text is copied exactly. Each distinction is recorded in spec §5; one that turns out wrong is a spec change first.

`planes/python-async-web/plane.yaml`:

````yaml
schema: thunderstruck.plane/v1
id: python-async-web
title: Python async web (FastAPI, Starlette)
maturity: seed
languages: [python]
detect:
  - {python_dependency: fastapi}
  - {python_dependency: starlette}
supersedes: []
cells:
  S02: {planned: "not yet written"}
  S03: {planned: "not yet written"}
  S04: {planned: "not yet written"}
  S05: {planned: "not yet written"}
  S06: {planned: "not yet written"}
  S07: {planned: "not yet written"}
  S09: {planned: "not yet written"}
  S10: {planned: "not yet written"}
  S11: {planned: "not yet written"}
  S12: {planned: "not yet written"}
  S13: {planned: "not yet written"}
  S14: {planned: "not yet written"}
  S15: {planned: "not yet written"}
  S16: {planned: "not yet written"}
  S17: {planned: "not yet written"}
  S18: {planned: "not yet written"}
  S19: {planned: "not yet written"}
  S29: {planned: "not yet written"}
  S30: {na: "the probe is declared in deployment YAML, which this plane's language does not cover"}
````

`planes/python-async-web/rubric.md`:

````markdown
## General

An `async def` endpoint, dependency or middleware runs on the event loop, one thread that serves every request in the process. FastAPI and Starlette run a plain `def` endpoint in a thread pool instead, so the same blocking call is correct there. Judge a call by the nearest enclosing function: a nested `def` handed to a thread runs in that thread. Work a coroutine awaits yields the loop; work it calls does not.

## S01

**Counts as protection.** `timeout=` on the call or the client. An `asyncio.timeout()` block or `asyncio.wait_for()` around the await. httpx applies 5 s to connect, read, write and pool waits when nothing is set.

**Does not count.** `requests` with no `timeout=`: it has no default. aiohttp's default `ClientTimeout`: 300 s in total, long enough to fill every worker during a stall. `timeout=None` on any client. A server or proxy timeout: it answers the caller, and the call goes on holding its connection.

**Baseline.** One shared `AsyncClient` with a timeout set where it is built covers every call made through it.

## S08

**Counts as protection.** An `asyncio.Semaphore` acquired inside each task. A fixed number of worker tasks reading a queue. A slice or page size that limits the list before it is gathered.

**Does not count.** `asyncio.TaskGroup` or `asyncio.gather` over a list whose length the caller or the database decides: both start every task at once. A client's connection pool limit on its own: the tasks still exist, hold memory and wait on the pool.

**Baseline.** `gather` over a fixed handful of named coroutines is bounded by the code itself.

## S27

**Counts as protection.** Handing the function over uncalled: `asyncio.to_thread(f, ...)`, `loop.run_in_executor(None, f)`, `run_in_threadpool(f, ...)`. An async client: `httpx.AsyncClient`, aiohttp, `AsyncSession`, `asyncio.create_subprocess_exec`.

**Does not count.** `requests`, `time.sleep`, `subprocess.run`, a synchronous driver or a SQLAlchemy `Session` called directly in an `async def`. A `timeout=` on that call: it bounds how long the loop is stopped, not whether. `asyncio.to_thread(f())`: `f` ran before the hand-over.

**Baseline.** Any of these in a plain `def` endpoint is correct: it runs in the thread pool. So is one in a script that `asyncio.run` drives with a single task.

## S28

**Counts as protection.** An `asyncio.Lock` around in-memory state, or around a call that a timeout bounds. A single-flight lock that re-checks the cache once acquired. `acquire()` wrapped in `asyncio.timeout()`.

**Does not count.** A `threading.Lock` held across an `await`: when a second coroutine on the loop tries to take it, the loop's only thread blocks and the holder can never resume. An `asyncio.Lock` held across a network call with no timeout: one stalled peer stops every waiter.

**Baseline.** A `threading.Lock` held for a few in-memory statements with no `await` inside is safe in a coroutine. A `Semaphore` held across a call is a concurrency limit, not a lock.
````

`planes/python-django/plane.yaml`:

````yaml
schema: thunderstruck.plane/v1
id: python-django
title: Python on Django
maturity: seed
languages: [python]
detect:
  - {python_dependency: django}
supersedes: []
cells:
  S01: {planned: "not yet written"}
  S02: {planned: "not yet written"}
  S03: {planned: "not yet written"}
  S04: {planned: "not yet written"}
  S05: {planned: "not yet written"}
  S06: {planned: "not yet written"}
  S07: {planned: "not yet written"}
  S08: {planned: "not yet written"}
  S10: {planned: "not yet written"}
  S11: {planned: "not yet written"}
  S12: {planned: "not yet written"}
  S13: {planned: "not yet written"}
  S14: {planned: "not yet written"}
  S15: {planned: "not yet written"}
  S16: {planned: "not yet written"}
  S18: {planned: "not yet written"}
  S19: {planned: "not yet written"}
  S30: {na: "the probe is declared in deployment YAML, which this plane's language does not cover"}
````

`planes/python-django/rubric.md`:

````markdown
## General

A Django view is synchronous unless it is written `async def`, and a synchronous view owns its worker for the whole request: blocking there is the design. What matters is how long the worker, its database connection and its row locks are held. A queryset is lazy. It reaches the database when it is iterated, sliced with a step, counted or tested for truth, not where it is built, so judge a loop where it runs. A management command or a data migration runs once, by hand, with nobody waiting.

## S09

**Counts as protection.** A lock or an in-flight marker taken before the rebuild, such as `cache.add(lock_key, 1, timeout)` acting as one, with the losers waiting or served the old value. A value refreshed by a scheduled job, never by a request.

**Does not count.** `cache.get_or_set()`: every process that misses computes the default, and only the store is an `add`. `functools.lru_cache`: it is per process, and concurrent misses all run the function.

**Baseline.** Cache-aside with no lock is fine when the rebuild is one indexed query: a few duplicate reads cost less than the lock.

## S17

**Counts as protection.** `timeout=` on `cache.set`, or none at all: Django's default is 300 s, unless `CACHES` sets `TIMEOUT` to something else.

**Does not count.** `timeout=None`, or `"TIMEOUT": None` in settings: the entry never expires. A key built from request input with a long timeout: each entry expires, and the set of keys still grows without limit.

**Baseline.** A `timeout=None` entry that is deleted on every write to its source, such as in a `post_save` handler, is a deliberate choice. A `queryset.update()` or `bulk_update()` sends no `post_save` and leaves it stale.

## S27

**Counts as protection.** `sync_to_async(f)(...)` around blocking work in an `async def` view. The `a`-prefixed ORM methods, such as `aget`, `acount` and `async for` over a queryset.

**Does not count.** `requests` or `time.sleep` called directly in an `async def` view, middleware or consumer. Gathering slow calls through `sync_to_async` on its default `thread_sensitive=True`: within a request they share one thread and run in turn.

**Baseline.** Blocking in a synchronous view is correct. A synchronous ORM call in an `async def` view does not stall the loop: Django raises `SynchronousOnlyOperation`, so the failure is an error, not a slow service.

## S28

**Counts as protection.** `select_for_update(nowait=True)` or `skip_locked=True`. A database `lock_timeout`. A cache or redis lock created with an expiry longer than the work it covers.

**Does not count.** An HTTP call inside `transaction.atomic()` after `select_for_update()`: the row stays locked until the outermost block ends, so the remote service decides how long. With `ATOMIC_REQUESTS` that block is the whole view. A redis lock with no `timeout`: a worker that dies holding it keeps it.

**Baseline.** `select_for_update()` around a read and a write of the same row is correct. Remote work queued with `transaction.on_commit` runs after the lock is released.

## S29

**Counts as protection.** `select_related` for a foreign key and `prefetch_related` for a many-side relation the loop reads. `annotate(Count(...))` in place of a count per row. `values()` and `values_list()`: the rows are not model instances.

**Does not count.** `prefetch_related("items")` followed by `row.items.filter(...)` or `.order_by(...)` in the loop: a changed queryset ignores the prefetched rows and queries again. `.only()` or `.defer()` when the loop reads a field they left out: one query per row.

**Baseline.** `row.author_id` reads a loaded column. A loop over a fixed handful of rows, or in a one-off command, is N+1 that nobody waits for.
````

`planes/python-celery/plane.yaml`:

````yaml
schema: thunderstruck.plane/v1
id: python-celery
title: Python workers on Celery
maturity: seed
languages: [python]
detect:
  - {python_dependency: celery}
supersedes: []
cells:
  S03: {planned: "not yet written"}
  S05: {planned: "not yet written"}
  S06: {planned: "not yet written"}
  S08: {planned: "not yet written"}
  S09: {planned: "not yet written"}
  S11: {planned: "not yet written"}
  S12: {planned: "not yet written"}
  S13: {planned: "not yet written"}
  S14: {planned: "not yet written"}
  S15: {planned: "not yet written"}
  S16: {planned: "not yet written"}
  S17: {planned: "not yet written"}
  S18: {planned: "not yet written"}
  S19: {planned: "not yet written"}
  S27: {planned: "not yet written"}
  S29: {planned: "not yet written"}
  S30: {na: "the probe is declared in deployment YAML, which this plane's language does not cover"}
````

`planes/python-celery/rubric.md`:

````markdown
## General

A task runs in a worker process with nobody waiting for the reply, so blocking is fine and a held worker slot is the cost: enough stuck tasks and the queue stops for everyone. Delivery decides what a crash does. By default a task is acknowledged before it runs, so a crash loses it. With `acks_late` it is acknowledged after, so losing the whole worker or its broker connection runs it again. Losing only the child process, as in an out-of-memory kill, still acknowledges it unless `task_reject_on_worker_lost` is set. No time limit applies unless one is set. Judge a retry by where it waits: `self.retry()` re-queues the task and frees the slot, `time.sleep()` holds it.

## S01

**Counts as protection.** A timeout on the client call itself. `soft_time_limit` on the task or in the app's config, with `SoftTimeLimitExceeded` handled or left to fail the task.

**Does not count.** The broker's `visibility_timeout`: it delivers the task a second time and leaves the first copy running. `expires`: it drops a task that has not started and does nothing to one that has. No limit at all: Celery sets none by default.

**Baseline.** `time_limit` alone does free the slot, by killing the worker's child process: cleanup code does not run, so it is a backstop behind a client timeout. The gevent pool ignores soft limits.

## S02

**Counts as protection.** `retry_backoff=True` with `autoretry_for`: exponential, with full jitter on by default and capped at 600 s by `retry_backoff_max`. A `countdown` computed with growth, a cap and jitter.

**Does not count.** `self.retry()` with no `countdown`: every attempt waits the same `default_retry_delay`, 180 s. `retry_backoff` on a task that calls `self.retry()` itself: the option applies only to `autoretry_for`. `retry_jitter=False`.

**Baseline.** `max_retries` defaults to 3, so the attempts are bounded unless it is set to `None`.

## S04

**Counts as protection.** `autoretry_for` naming transient errors only, such as connection errors and timeouts. `dont_autoretry_for` naming the permanent ones. A handler that calls `self.retry()` for some errors and lets the rest fail.

**Does not count.** `autoretry_for=(Exception,)` with nothing excluded: a bad argument or a 404 is retried until the attempts run out. `except Exception as exc: raise self.retry(exc=exc)`, which is the same by hand.

**Baseline.** `self.retry()` raises `Retry`. A bare `raise self.retry(...)` is the documented form, not a swallowed error.

## S07

**Counts as protection.** A write that a second run repeats harmlessly: an upsert, a unique constraint, or a check of a recorded task key in the same transaction. A long job split into tasks that each finish one page.

**Does not count.** `acks_late=True` on a task that inserts, charges or sends with none of those: it runs again when the worker or its broker connection is lost. `get_or_create` with no unique constraint behind it: two copies both create. A result backend: it records that a task ended, not what it had done.

**Baseline.** With default early acknowledgement a crash loses the task and does not repeat it. A retry still repeats what ran before the error.

## S10

**Counts as protection.** One layer that retries: the task's own `autoretry_for` or `self.retry()`, with the HTTP client inside set to none, or the client's `Retry` inside a task that does not retry.

**Does not count.** A retrying task around a client that retries as well, such as a session with a urllib3 `Retry`, a tenacity function or a boto3 client on its defaults: the attempts multiply. A task that retries and also dispatches a subtask that retries.

**Baseline.** `task_publish_retry` retries sending the message to the broker, not the task. It is not a layer on the task's own calls.

## S28

**Counts as protection.** A redis or cache lock with an expiry longer than the task's time limit, released in a `finally`. `blocking=False` or `blocking_timeout=`, so a task that cannot have the lock ends or retries.

**Does not count.** `redis.lock(name)` with no `timeout`: a worker killed while holding it blocks every later run until someone deletes the key. An expiry shorter than the work: a second worker starts while the first still runs.

**Baseline.** A `threading.Lock` in a prefork worker guards one process only. It does no harm there, and it does not make a task run once.
````

- [ ] **Step 5:** Run `uv run scripts/gen_plane_docs.py`, then `PYTEST tests/test_python_planes.py tests/test_planes.py tests/test_docs_in_sync.py -q`. Expected: PASS.
- [ ] **Step 6:** Commit:

```bash
git add scripts/fracture_planes.py scripts/gen_plane_docs.py planes/python-async-web planes/python-django planes/python-celery tests/test_python_planes.py skills/stability-catalog/references/planes.md
git commit -m "Planes for async web, Django and Celery, selected by dependency (#160)"
```

---

### Task 6: The calibration record (AC-3)

**Files:**
- Modify: `docs/calibration/python.md`

The archives are PyPI source releases, so an entry names the package, the version and the archive's sha256 in place of a commit. Unpack each into its own empty directory outside the checkout. They are untrusted data: read them, run nothing from them.

| Archive | sha256 |
|---|---|
| `khoj-2.0.0.tar.gz` | `7800a6c5288821264ab1f1029f236a18a32be455c141c033dd598c71fd2e405b` |
| `openhands_ai-1.11.0.tar.gz` | `95bf563bd3d34876ea6284e28321c034fa44491a46b21e32bf5cc54d118bbf78` |
| `zulip-0.9.1.tar.gz` | `abeba4147625107f690bb633143fdf36cd665fe037b3871011fd4b1e3dc081e8` |
| `apache_superset-6.1.0.tar.gz` | `56976e5773864f906e30a689dec2641e554286e8be860ecc1e3d4ff5ff6b2e32` |
| `prefect-3.9.9.tar.gz` | `00dc00a34580fe92089d373fb5d02afb84b3b04ae82f01d34ea9ba85db993a92` |
| `netbox-4.7.8.tar.gz` | `11386f690e33483ed406cae58424d95b938b3f4f3590b76140d322eb335b25eb` |
| `pretix-2026.10.2.tar.gz` | `c390b3e982e5db7c7c10f28dac808c04033c55b233e6552af667a0af6cea0e60` |

- [ ] **Step 1:** Download the seven archives from PyPI, verify each sha256, unpack, and `git init`, add and commit each tree: `calibrate.py` reads tracked files.
- [ ] **Step 2:** Run `uv run scripts/calibrate.py --repo <tree> --lang python --patterns S27,S28,S29` over each. Expected:

| Package | Hits |
|---|---|
| khoj 2.0.0 | S27 `src/khoj/routers/notion.py:66` |
| openhands-ai 1.11.0 | S27 `openhands/app_server/user/skills_router.py:264`, `:280` |
| zulip 0.9.1 | S27 `integrations/bridge_with_matrix/matrix_bridge.py:356` |
| apache-superset 6.1.0 | S27 `superset/mcp_service/sql_lab/tool/execute_sql.py:95`, `save_sql_query.py:78`; S29 `superset/tasks/cache.py:213` |
| prefect 3.9.9 | S28 `src/prefect/events/clients.py:555` |
| netbox 4.7.8 | S29 `netbox/dcim/filtersets.py:2324`; `netbox/ipam/filtersets.py:809`, `:939`, `:1459`, `:1468`, `:1477` |
| pretix 2026.10.2 | none |

- [ ] **Step 3:** Read each hit yourself and judge it against the pattern's `failure_if_absent`. The spec's judgments are not a substitute. A false positive is either fixed with a new `negative_<shape>.py` or recorded with its reason.
- [ ] **Step 4:** Add a section `## Batch — S27, S28 and S29 (#160)` in the log's existing format: the archives, one line per hit with its verdict, and spec §6's three limits (what "true" means, tuned on the same code, small n). If an archive cannot be reached, say which hits were therefore not re-judged. Do not copy their verdicts.
- [ ] **Step 5:** Commit:

```bash
git add docs/calibration/python.md
git commit -m "Calibration record for Python S27, S28 and S29 (#160)"
```

---

### Task 7: Documentation and the version

**Files:**
- Modify: `README.md`, `CONTRIBUTING.md`, `CLAUDE.md`, `CHANGELOG.md`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `pyproject.toml`, `uv.lock`

- [ ] **Step 1:** `README.md`, *Fracture planes*: after the sentence ending "in the [coverage matrix](…)", add: "Three more cover Python: `python-async-web` (FastAPI, Starlette), `python-django` and `python-celery`. Each is active when a Python manifest declares the framework as a runtime dependency; an optional extra or a development group does not count, and a project on two of them gets both."
- [ ] **Step 2:** `CONTRIBUTING.md`, "Adding a plane": add that a Python plane is detected with `{python_dependency: <normalised name>}`, because `contains` cannot tell a dependency from an extra.
- [ ] **Step 3:** `CLAUDE.md`, the paragraph "Planes are plugin content": add "A Python plane is selected by a declared runtime dependency (`py_requirements.py`), never by an extra, a dev group or a lock file."
- [ ] **Step 4:** Bump to the next minor above current `main` (`0.22.0` from `0.21.0`) in the four version files, and add the `CHANGELOG.md` heading. *Added*: the three detectors, the three planes, the `python_dependency` rule. *Changed*: Python hotspots with a new lead or a plane are investigated again on the first scan after upgrading; every other bundle keeps its bytes and its cached finding.
- [ ] **Step 5:** Run `PYTEST tests/test_docs_in_sync.py tests/test_plugin_paths.py -q`. Expected: PASS. Commit:

```bash
git add README.md CONTRIBUTING.md CLAUDE.md CHANGELOG.md .claude-plugin/plugin.json .claude-plugin/marketplace.json pyproject.toml uv.lock
git commit -m "Document the Python planes, 0.22.0 (#160)"
```

---

### Task 8: Verify the whole change (AC-1 to AC-7)

**Files:** none.

- [ ] **Step 1:** Run the full suite with nothing deselected. Expected: exit 0, and no skip that Task 0 did not have. `test_java_detectors_are_fast_on_pathological_input` measures wall time and can fail when the machine is busy: if it is the only failure, run it alone and say so.
- [ ] **Step 2:** Run `gen_catalog_docs.py`, `gen_plane_docs.py` and `gen_sample_report.py`, each with `--check`, and `scripts/validate_plugin.py`. Expected: exit 0. The samples do not change: the fixture has no Python stack.
- [ ] **Step 3 (AC-5):** On the test fixture, run `signals.py` and `bundle.py` from `main` and from the branch. Expected: identical `bundles/*.md`.
- [ ] **Step 4 (AC-5, AC-6):** On the khoj and pretix trees from Task 6, run `signals.py`, `bundle.py` twice, and `report.py`. Expected: the same bundle hashes both times, and in `report.md`:
  - khoj: ``Planes applied: `python-async-web` (matched `pyproject.toml`), `python-django` (matched `pyproject.toml`)``
  - pretix: ``Planes applied: `python-celery` (matched `pyproject.toml`), `python-django` (matched `pyproject.toml`)``

  This run has no investigators, so its report lists the hotspots as not analysed. Say so in the PR. The success measures about findings and verdicts need a full scan and are the maintainer's, after merge.
- [ ] **Step 5:** In the PR state the precision per detector with package, version and n, the cells per plane from the matrix, and that no benchmark figure was used. Leave the ticket's checklist for the maintainer.
