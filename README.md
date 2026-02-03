# ⚙️ Governor

> **⚠️ WORK IN PROGRESS (WIP):** This project is part of an ongoing Python concurrency lab. Features, architecture, and documentation are subject to frequent changes as I optimize the crawler.

**Governor** is a high-performance asynchronous crawler designed to demonstrate the power (and constraints) of modern Python concurrency. This lab focuses on transitioning from "scripting" to "systems engineering."

## How I run it
```
python3 -m venv governor
source governor/bin/activate
...
deactivate
```

### 🛠 Core Objectives
* **Concurrency Primitives:** Deep dive into the `asyncio` Event Loop and the Reactor Pattern.
* **Flow Control:** Implementation of a "Leaky Bucket" rate-limiter to manage request pressure.
* **Modern Type Systems:** Utilizing Python 3.12+ Protocols for structural subtyping and Pydantic V2 for strict schema enforcement.
* **Persistence:** Non-blocking I/O operations using `aiosqlite` and `aiohttp`.

### 🧪 Success Metric
The system must successfully ingest and validate 1,000 pages in <30 seconds while adhering to a strict 50ms per-request jitter window.
