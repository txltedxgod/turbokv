# TurboKV

[English](README.md) · [Українська](README.uk.md)

[![C++ CI](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/Build-CMake-064F8C?logo=cmake&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

An in-memory key-value database written in **Modern C++17** with per-key TTL expiration, a binary Write-Ahead Log (WAL) for crash recovery, and a multi-threaded TCP server.

## Highlights

- **Thread-safe KV engine** — concurrent read/write synchronization with lazy and background TTL expiration (`src/engine.cpp`).
- **Crash-safe WAL** — binary Write-Ahead Log recording `SET`, `DEL`, and `CLEAR` mutations and replaying them on startup (`src/wal.cpp`).
- **Line-oriented TCP protocol** — supports `PING`, `SET <key> <value> [ttl]`, `GET`, `DEL`, `EXISTS`, and `STATS` (`src/server.cpp`).
- **Verified with CTest** — engine and TTL expiration test suites (`tests/test_engine.cpp`, `tests/ttl_test.cpp`).

---

## Architecture

```mermaid
flowchart LR
    CLI[TCP Clients / nc] -->|TCP :6380| SRV[Server src/server.cpp]
    SRV --> ENG[KV Engine src/engine.cpp]
    ENG -->|SET / DEL / CLEAR| WAL[Binary WAL src/wal.cpp]
    WAL -. startup replay .-> ENG
```

## Project layout

```text
include/turbokv/   # Public headers (engine.hpp, server.hpp, wal.hpp, types.hpp)
src/               # Engine, WAL persistence, TCP server, CLI entrypoint
tests/             # Unit tests (test_engine.cpp, ttl_test.cpp)
examples/          # C++ client demo (client_demo.cpp)
benchmarks/        # Throughput benchmark (bench.cpp)
```

## Quick start

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/turbokv_server --port 6380 --wal ./data/turbokv.wal
```

### Docker

```bash
docker build -t turbokv .
docker run --rm -p 6380:6380 turbokv
```

## Usage (TCP)

```text
$ nc localhost 6380
PING
+PONG
SET session:1 active 60
+OK
GET session:1
active
EXISTS session:1
:1
```

## Testing

```bash
ctest --test-dir build --output-on-failure
```

## License

[MIT](LICENSE)
