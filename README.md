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

## Bitcoin Explorer in Go (Day 2)

- Built a CLI Bitcoin Explorer using only Go's standard library (`net/http`, `encoding/json`).
- Implemented a JSON-RPC client with separate handlers for node-level (`callRPC`) and wallet-level (`callWalletRPC`) calls to keep authentication and endpoint handling explicit.
- Five challenges completed:
	1. Blockchain info (chain, blocks, difficulty)
	2. Wallet balance
	3. List recent transactions
	4. Decode a transaction (inputs/outputs, coinbase detection)
	5. Block details (hash, height, nonce, previous hash, tx list)
- Learned typed struct decoding vs loose map parsing and idiomatic Go error-as-value patterns for robust RPC handling.

## Lightning Network (Day 3)

- Compiled LND v0.21.0-beta from source using Go 1.22.2.
- Configured and ran two independent LND nodes (Alice and Bob) on regtest for channel testing and payment experiments.
- Resolved ZMQ integration by rebuilding Bitcoin Core with `-DWITH_ZMQ=ON` and updating `bitcoin.conf` with global `zmqpubrawblock` / `zmqpubrawtx` settings so LND and monitoring tools could subscribe to raw block/tx events.
- Created and unlocked encrypted LND wallets for each node and verified peer connectivity.
- [Add: channel opening, invoice payment, multi-hop routing results once completed]
