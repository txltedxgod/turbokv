# turbokv

[English](README.md) · [Українська](README.uk.md)

[![C++ CI](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/turbokv/actions/workflows/ci.yml)

In-memory key-value сховище на Modern C++17 із підтримкою Time-To-Live (TTL), бінарного Write-Ahead Log (WAL) для відновлення після збоїв та багатопотокового TCP-протоколу.

![Демо терміналу TurboKV](assets/demo.gif)

## Архітектура

- **Рушій (`include/turbokv/engine.hpp`, `src/engine.cpp`)**: Потокобезпечне сховище ключ-значення з лінивим та фоновим видаленням прострочених записів за TTL.
- **Write-Ahead Log (`include/turbokv/wal.hpp`, `src/wal.cpp`)**: Записує операції `SET`, `DEL` і `CLEAR` на диск та відтворює журнал під час старту.
- **TCP-сервер (`include/turbokv/server.hpp`, `src/server.cpp`)**: Підтримує команди `PING`, `SET`, `GET`, `DEL`, `EXISTS` та `STATS`.

## Швидкий запуск

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/turbokv_server --port 6380 --wal ./data/turbokv.wal
```

Приклад сесії:

```text
$ nc localhost 6380
PING
+PONG
SET session:1 active 60
+OK
GET session:1
active
```

## Тести

```bash
ctest --test-dir build --output-on-failure
```

## Ліцензія

[MIT](LICENSE)
