# turbokv

[English](README.md) · [Українська](README.uk.md)

[![C++ CI](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml)

An in-memory key-value store written in Modern C++17 with Time-To-Live (TTL) expiration, binary Write-Ahead Logging (WAL) crash recovery, and a multithreaded TCP protocol.

![TurboKV Terminal Demo](assets/demo.gif)

## Architecture

- **Engine (`include/turbokv/engine.hpp`, `src/engine.cpp`)**: Thread-safe key-value storage with lazy and background TTL expiration.
- **Write-Ahead Log (`include/turbokv/wal.hpp`, `src/wal.cpp`)**: Appends `SET`, `DEL`, and `CLEAR` records to disk and replays them on startup.
- **TCP server (`include/turbokv/server.hpp`, `src/server.cpp`)**: Handles `PING`, `SET`, `GET`, `DEL`, `EXISTS`, and `STATS` commands.

## Quick start

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/turbokv_server --port 6380 --wal ./data/turbokv.wal
```

Example session:

```text
$ nc localhost 6380
PING
+PONG
SET session:1 active 60
+OK
GET session:1
active
```

## Tests

```bash
ctest --test-dir build --output-on-failure
```

## License

[MIT](LICENSE)
