# Bitcoin Bootcamp — Building Bitcoin Core, a Go Explorer, and a Lightning Network from Scratch

## Overview
Hands-on 5-day bootcamp focused on building Bitcoin software from source and operating a complete testing environment on a local machine. Participants compiled Bitcoin Core, ran regtest nodes, implemented a JSON-RPC Bitcoin explorer in Go, and compiled and operated LND — all without requiring root or sudo access.

## Environment Setup (Day 1)

- Compiled Bitcoin Core v31.99.0 from source on Ubuntu without sudo access.
- Used micromamba to install build dependencies (cmake, libevent, libboost, libsqlite3, zeromq) into a user-space environment (`~/local-env`).
- Configured and built with:

```bash
cmake -B build -DENABLE_IPC=OFF -DWITH_ZMQ=ON
cmake --build build -- -j$(nproc)
```

- Ran a regtest node, created a wallet, mined 103+ blocks, and sent transactions to validate UTXOs and wallet state.
- Explored RPC commands including `getblockchaininfo`, `listtransactions`, `gettransaction`, `getrawtransaction`, and `getblock` to inspect chain and transaction internals.
