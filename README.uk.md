# TurboKV

[English](README.md) · [Українська](README.uk.md)

[![C++ CI](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/Build-CMake-064F8C?logo=cmake&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory сховище ключів і значень на **Modern C++17** із підтримкою часу життя (TTL), бінарного Write-Ahead Log (WAL) для відновлення після збоїв та багатопотокового TCP-сервера.

## Ключові особливості

- **Потокобезпечний рушій** — синхронізація конкурентного доступу з лінивим та фоновим видаленням прострочених ключів (`src/engine.cpp`).
- **Журнал WAL** — бінарний Write-Ahead Log фіксує операції `SET`, `DEL` і `CLEAR` на диску та відтворює їх під час запуску (`src/wal.cpp`).
- **Текстовий TCP-протокол** — підтримує команди `PING`, `SET <key> <value> [ttl]`, `GET`, `DEL`, `EXISTS` і `STATS` (`src/server.cpp`).
- **Покриття тестами CTest** — модульні тести рушія та TTL (`tests/test_engine.cpp`, `tests/ttl_test.cpp`).

---

## Архітектура

```mermaid
flowchart LR
    CLI[TCP-клієнти / nc] -->|TCP :6380| SRV[Сервер src/server.cpp]
    SRV --> ENG[KV-рушій src/engine.cpp]
    ENG -->|SET / DEL / CLEAR| WAL[Бінарний WAL src/wal.cpp]
    WAL -. відтворення при старті .-> ENG
```

## Структура проєкту

```text
include/turbokv/   # Заголовкові файли (engine.hpp, server.hpp, wal.hpp, types.hpp)
src/               # Рушій, WAL, TCP-сервер і точка входу
tests/             # Юніт-тести (test_engine.cpp, ttl_test.cpp)
examples/          # Приклад клієнта на C++ (client_demo.cpp)
benchmarks/        # Бенчмарк продуктивності (bench.cpp)
```

## Швидкий старт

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

## Використання (TCP)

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

## Тестування

```bash
ctest --test-dir build --output-on-failure
```

## Ліцензія

[MIT](LICENSE)
