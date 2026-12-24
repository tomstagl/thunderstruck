# Python fracture planes and the S27–S29 detectors — design

**Ticket:** #160 (its acceptance criteria are referred to as `AC-n` and not repeated here)
**Plan:** [`2026-12-24-python-fracture-planes.md`](../plans/2026-12-24-python-fracture-planes.md)
**Builds on:** the plane mechanism of #112, [its design](2026-11-20-fracture-planes-design.md)
**Written against:** `main` at `1685297` (0.21.0). Code links are pinned to it.

Everything here was prototyped and run before it was written down. Figures say what they were measured on.

## 1. What is missing

The mechanism exists: a script selects planes, and the bundle and the brief carry them. For Python three things do not:

- **No detector for [S27](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/catalog/stability.yaml#L1313-L1337), [S28](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/catalog/stability.yaml#L1338-L1378) or [S29](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/catalog/stability.yaml#L1379-L1400).** A plane section reaches the investigator only for a pattern with a lead, so those sections would be dead text.
- **No plane.**
- **No way to select one correctly.** A [detect rule](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/scripts/fracture_planes.py#L35-L45) is a file glob and a substring. For Python the substring is wrong in both directions: `django` is in `django-celery-beat`, in `djangorestframework-stubs`, in an optional extra and in a comment.

## 2. Three planes

| Plane | Selected by a runtime dependency on | Sections written |
|---|---|---|
| `python-async-web` | `fastapi`, `starlette` | S01 S08 S27 S28 |
| `python-django` | `django` | S09 S17 S27 S28 S29 |
| `python-celery` | `celery` | S01 S02 S04 S07 S10 S28 |

All are `seed`, `languages: [python]`, `supersedes: []`. S30 is not applicable: the probe is declared in deployment YAML, which has its own detector. Every other cell is `planned`, "not yet written".

- **A repository on two stacks gets both planes.** They describe different call sites: a Django view owns a web worker, a Celery task owns a worker slot. Neither text is wrong when the other applies. The existing 12% cap on plane text drops whole sections and names them, so two planes cannot crowd out source.
- **Flask is left out.** A synchronous WSGI view needs no distinction that the catalog does not already make.
- **aiohttp does not select the async plane.** Six projects in the corpus (§6) declare it; one, homeassistant, runs its server and the other five only use the client. The dependency says little about the stack. An aiohttp server therefore gets the S27–S29 leads and no plane.

## 3. Selecting by dependency

A detect rule may be `{python_dependency: <name>}`, standing alone, where the name is already normalised (PEP 503). It matches when a tracked Python manifest **declares that package as a runtime dependency**. A new module, `py_requirements.py`, answers "which packages does this text declare": pure, stdlib only, text in and names out.

| Manifest | Counted | Not counted |
|---|---|---|
| `pyproject.toml` | `[project] dependencies`, non-optional `[tool.poetry.dependencies]` | `optional-dependencies`, `dependency-groups`, poetry groups |
| `setup.cfg` | `install_requires` | `extras_require` |
| `Pipfile` | `[packages]` | `[dev-packages]` |
| `requirements*.txt/.in`, `requirements/*.txt/.in` | requirement lines | a path naming dev, test, docs, lint, ci, examples or similar; a compiled line whose `# via` names only other packages |

- **A library that needs the framework at run time is selected** (`fastapi-users`, `django-oscar`): its code runs on that stack.
- **Not read:** `setup.py`, because it is code and the scan runs none, and lock files, because they list what other packages pulled in. A project that declares its stack only there gets no plane. That is the safe direction: it is scanned as today.
- A manifest is parsed whole, so the 64 KiB `contains` limit does not fit: one corpus project's `pyproject.toml` is 69 KB and lost both its planes to it. The limit for this rule is 1 MiB; past that the file is not read and a warning says so. The cap of 25 candidate files per rule and the scan's own file filter apply unchanged.
- A manifest that does not parse declares nothing.
- `deps.py` has [requirement parsing](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/scripts/deps.py#L209-L260) already, but it mixes extras and dev groups in on purpose (it looks for source to snapshot) and needs `packaging`, which `signals.py` does not have. Sharing would change one of the two.

`matched_by` stays the manifest's path, so the report line needs no change.

## 4. The detectors

"Is this call directly inside an `async def`?" and "does this `with lock:` contain an `await`?" are questions about structure. A line window gets them wrong both ways: a nested `def` handed to a thread looks like a blocking call. So the three handlers use `ast.parse` in a new module, `scripts/detectors/python_ast.py`, reached through the existing [`module` detector kind](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/scripts/detectors/__init__.py#L182-L195). `ast.parse` builds a tree from text; nothing scanned is compiled, imported or run.

**S27, blocking call on the loop** (`medium`). A call that runs in the body of an `async def`, not in a nested function, class or lambda, and is one of: `time.sleep`; a `requests` or module-level `httpx` verb; `urlopen`; `subprocess.run` and its siblings; `os.system`; a synchronous database `connect`; `smtplib.SMTP`; a blocking `socket` lookup or connect; a call on a `requests.Session`, `httpx.Client` or connection made in the same function; a synchronous SQLAlchemy `session.query(...)` chain. Names go through the file's imports, so an object that happens to be called `requests` is not one. Passing the function uncalled to `asyncio.to_thread` or an executor is not a call and never matches.
Left out: `open()`, since local disk reads are short and flagging them buries the rest, and `subprocess.Popen`, which returns at once.

**S28, lock held or never released** (`low`). Three shapes: a `threading` lock held across an `await` or a call from the S27 list, by `with` or by an untimed `acquire()`; an `asyncio.Lock` held across an awaited client call with neither `timeout=` nor a timeout block; a redis or cache `.lock(name)` with no expiry. An untimed `acquire()` around a few statements is ordinary correct code and is not a lead. A semaphore is not a lock: holding one across a call is how S05 and S08 want fan-out bounded.

**S29, a query per row** (`medium`). A `for` over a Django `.objects` chain, or a variable assigned from one, whose body calls a related manager on the row; or a `for` over a SQLAlchemy query whose body iterates an attribute of the row. `select_related`, `prefetch_related`, `values`, `annotate` or a SQLAlchemy loader option silences it. Not detected: `row.author.name`, a foreign key, because without the model it looks the same as any attribute.

A file that does not parse (Python 2, a template, newer syntax) has no hits; the scanned file's own `SyntaxWarning`s are suppressed. The tree is parsed once per file and only after a cheap text check, so files with no `async def`, lock or query cost nothing.

S28 already carries [`fix_touches`](https://github.com/tomstagl/thunderstruck/blob/16852970873f41e6cc7f245d094dc8e70020b68e/catalog/stability.yaml#L1338-L1378) and S27 and S28 `dormant`, per pattern and not per language, so both now apply to Python with no further change.

## 5. The distinctions, and what each rests on

AC-2 allows a written section only for a recorded distinction. This is the record. "Source" means read in the released package, at the version named; "docs" means the project's own documentation, for Django 6.1.4 and Celery 5.7.0 read as shipped in the release; "code" means it follows from the language or from the detector's definition.

| Plane, pattern | Distinction | Rests on |
|---|---|---|
| async, General | A plain `def` endpoint runs in a thread pool | source: fastapi 0.168.4 `run_endpoint_function` |
| async, S01 | httpx defaults to 5 s; aiohttp to 300 s total; requests to none | source: httpx 0.29.0, aiohttp 3.14.5, requests 2.34.2 |
| async, S08 | `gather` and `TaskGroup` start everything at once | source: CPython `asyncio` |
| async, S27 | A timeout bounds the stall and does not remove it; `to_thread(f())` runs `f` first | code |
| async, S28 | A thread lock held across `await` can stop the loop for good | code |
| django, S09 | `get_or_set` computes the default in every process that misses | source: Django 6.1.4 `BaseCache.get_or_set` |
| django, S17 | Cache entries expire after 300 s unless told otherwise; `None` means never | source: Django 6.1.4; docs: cache framework |
| django, S27 | The ORM raises in an async context, it does not block; `sync_to_async` is thread-sensitive by default, scoped to the request | docs: async support; source: asgiref, Django's ASGI handler |
| django, S28 | A row lock lives until the outermost `atomic` ends | docs: `select_for_update`, `ATOMIC_REQUESTS` |
| django, S29 | `.filter()` on a prefetched relation queries again; a one-off command is N+1 nobody waits for | docs: `prefetch_related`; calibration: §6 |
| celery, General and S07 | Early acknowledgement loses a task on a crash. Late repeats it when the whole worker or its connection is lost, but not when only the child process is killed, unless `task_reject_on_worker_lost` | source: celery 5.7.0 `Request.on_failure`, defaults; docs: tasks, configuration |
| celery, S01 | No time limit by default; `visibility_timeout` redelivers and does not stop | source: celery 5.7.0; docs: redis broker, workers (the gevent pool has no soft limit) |
| celery, S02 | `retry_backoff` acts only through `autoretry_for`; its jitter is on and its cap 600 s; a bare `retry()` waits 180 s, 3 times | source: celery 5.7.0 `autoretry.py`, `Task` |
| celery, S04 | `dont_autoretry_for` excludes permanent errors | source: celery 5.7.0 `autoretry.py` |
| celery, S10 | `task_publish_retry` covers sending to the broker only | source: celery 5.7.0 defaults; docs: calling tasks |
| celery, S28 | A redis lock has no expiry unless given one | source: redis 8.2.1 `Redis.lock` |

The Celery text was written from Celery's source and documentation. The labelled Celery set, its verdicts and the trigger.dev holdout were not opened (AC-7). The Celery repository does not declare itself as a dependency, so `python-celery` is not even selected on that benchmark.

## 6. What the prototype measured

Corpus: 38 packages from PyPI source releases, 27,430 non-test Python files. They are releases, not commits: this session could reach no other GitHub repository.

| Detector | Hits | Judged true | What they are |
|---|---|---|---|
| S27 | 6 | 6 | HTTP in an OAuth callback (khoj), `git` for up to 120 s (openhands-ai, 2), `urlopen` in a bridge (zulip), synchronous SQLAlchemy (apache-superset, 2) |
| S28 | 1 | 1 | an `asyncio.Lock` held across a websocket send (prefect) |
| S29 | 17 | 16 | six request filters in netbox; the rest mostly management commands and migrations. The false one is evennia's tag handler, which is not a related manager |

How far that goes:

- **"True" means the code does what the lead says**, not that it will cause an incident. Nearly half the S29 hits are one-off commands or migrations, which is why the Django plane's baseline says so.
- **The numbers are after tuning.** 16 false hits in earlier rounds shaped S28 and S29, and their shapes are now negative samples, so this is the precision on code the rules were fitted to. n is small, and for S28 it is 1.
- **Recall was checked for S27 only.** Ruff's `ASYNC210/220/221/222/251` found five non-test hits: four are ours, the fifth is a `Popen`, left out on purpose. Ours adds two that Ruff has no rule for.

Selection on the same corpus: 26 projects were given at least one plane, each for a package its manifest declares. `sentry-sdk`, `litellm` and `mlflow`, which name a framework only as an extra, were given none. Three were given none although they run on one: `homeassistant` (an aiohttp server), and `kolibri` and `langflow-base`, whose release archives hold no manifest that declares it. The others use none of the three stacks.

Cost: the largest hand-written file, 344 KB, takes 0.2 s for all three. A 6 MB data file takes 1.2 s, nearly all of it the parse.

## 7. Unchanged repositories

A bundle changes when its file has a new lead or its repository a new plane. The prototype was compared with `main` on the test fixture and on buildbot, with neither: every bundle was byte-identical. A Python file with an S27, S28 or S29 lead is a changed bundle even with no plane, and that is the purpose of the detector. AC-5 is worded accordingly in the ticket.

After an upgrade, Python hotspots with a plane or a new lead are investigated again once. The changelog says so.

## 8. Test strategy

- **Samples** for each pattern: positives for every shape in §4, and negatives taken from the correct code that tripped the earlier rounds (a fresh lock, a manager's own `.lock(id)`, a JSON field's `.get("k")`, a semaphore) and from the offloading idioms.
- **Handlers never raise:** Python 2, a syntax error, a null byte, a BOM, an empty file, nesting past the parser's limit.
- **Manifests:** every row of §3's table, and broken files.
- **Selection:** each stack, both stacks at once, a nested service, and each near miss in AC-1.
- **Two gates over the shipped planes:** a written section needs a Python detector, and a Tier A pattern without one must be `na` (AC-4).
- The speed test measures CPU time. The Java one measures wall time and fails on a loaded machine; that was seen while building this and is not changed here.

## 9. Decisions

- **`ast`, not regex.** Rejected: more regex windows, which cannot see a nested function. Rejected: depending on Ruff, which would make a scan need a second tool.
- **A rule for dependencies, not a stricter `contains`.** Rejected: a regex in `contains`, which still cannot tell an extra from a dependency across four formats.
- **S28 at `low`, S27 and S29 at `medium`.** One hit is no basis for more, and six hits are too few for `high`.
- **Rubrics say what is false protection first of all.** That is where a model that knows the framework in general goes wrong in particular.

## 10. Open design questions

None blocks the build. Foreign-key N+1 needs the model definitions, and an aiohttp server needs a rule that reads source. Both are follow-ups.
