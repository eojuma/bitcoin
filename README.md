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

## Key Concepts Learned

- JSON-RPC architecture: how Bitcoin Core exposes RPC endpoints and how clients authenticate and make node-level vs wallet-level calls.
- UTXO model: transaction inputs, outputs, and coinbase transaction identification.
- Block structure and chain linking via previous block hashes, nonce, and merkle roots.
- Payment channels: 2-of-2 multisig funding transactions, commitment transactions, HTLCs, and basics of onion routing for multi-hop payments.
- Techniques for building software in restricted/no-sudo Linux environments using user-space package managers and local build prefixes.

## Tech Stack

- Go 1.22
- Bitcoin Core (CMake build process)
- LND (Lightning Network Daemon)
- micromamba (user-space package/env manager)
- Linux (Ubuntu) with zsh

## Challenges & Solutions (Lessons Learned)

- No-sudo dependency resolution: used micromamba to install build-time and runtime libraries into a user-local prefix (`~/local-env`) and adjusted `PKG_CONFIG_PATH`, `LD_LIBRARY_PATH`, and `PATH` to use these libraries during the build and runtime.
- ZMQ integration: LND and external tools require Bitcoin Core ZMQ publishers. Fix involved rebuilding Bitcoin Core with `-DWITH_ZMQ=ON` and configuring `bitcoin.conf` with global `zmqpubrawblock` and `zmqpubrawtx` endpoints. Restarting the node with the updated build resolved subscription failures.
- LND config changes between versions: observed small format and flag differences between releases; pinned LND version to v0.21.0-beta and verified `lnd.conf` keys and startup flags against that release's docs to avoid runtime parsing errors.

---

If you'd like, I can also:

- Add transcripts or logs for channel open/payment experiments once available.

## Example Go JSON-RPC Snippets

Below are concise example snippets used in the Day 2 explorer to call node-level and wallet-level RPCs using only Go's standard library. These illustrate `callRPC` (node-level) and `callWalletRPC` (wallet-level) patterns and error handling.

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
)

type rpcRequest struct {
	Jsonrpc string        `json:"jsonrpc"`
	ID      string        `json:"id"`
	Method  string        `json:"method"`
	Params  []interface{} `json:"params"`
}

type rpcResponse struct {
	Result json.RawMessage `json:"result"`
	Error  *struct{ Code int; Message string } `json:"error"`
}

// callRPC makes a node-level RPC call (bitcoind RPC server)
func callRPC(rpcURL, user, pass, method string, params []interface{}) (json.RawMessage, error) {
	reqBody := rpcRequest{"2.0", "1", method, params}
	buf, _ := json.Marshal(reqBody)

	req, _ := http.NewRequest("POST", rpcURL, bytes.NewReader(buf))
	req.SetBasicAuth(user, pass)
	req.Header.Set("Content-Type", "application/json")

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	body, _ := io.ReadAll(resp.Body)
	var r rpcResponse
	if err := json.Unmarshal(body, &r); err != nil {
		return nil, err
	}
	if r.Error != nil {
		return nil, fmt.Errorf("rpc error %d: %s", r.Error.Code, r.Error.Message)
	}
	return r.Result, nil
}

// callWalletRPC calls the wallet RPC by specifying the rpc path with wallet name
func callWalletRPC(rpcURL, user, pass, wallet, method string, params []interface{}) (json.RawMessage, error) {
	// wallet path: http://host:port/wallet/<walletname>
	walletURL := rpcURL + "/wallet/" + wallet
	return callRPC(walletURL, user, pass, method, params)
}

// Usage example (parse JSON into typed structs as needed):
// res, err := callRPC("http://127.0.0.1:18443", "user", "pass", "getblockchaininfo", nil)
// var info GetBlockchainInfo
// json.Unmarshal(res, &info)
```

## Regtest Commands & Example Logs

Quick commands used during Day 1 to run `bitcoind` on regtest, create wallets, mine blocks, and inspect results.

1) `bitcoin.conf` (example placed in a regtest datadir):

```ini
regtest=1
server=1
rpcuser=rpcuser
rpcpassword=rpcpass
rpcallowip=127.0.0.1
zmqpubrawblock=tcp://127.0.0.1:28332
zmqpubrawtx=tcp://127.0.0.1:28333
```

2) Start `bitcoind` with a local datadir (no sudo required):

```bash
bitcoind -daemon -datadir=$HOME/.bitcoin-regtest -conf=$HOME/.bitcoin-regtest/bitcoin.conf
```

3) Create a wallet, mine blocks, and list transactions:

```bash
# create a wallet
bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass createwallet mywallet

# get new address and mine 103 blocks to it
ADDR=$(bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass getnewaddress)
bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass generatetoaddress 103 $ADDR

# wallet info and recent txs
bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass -rpcwallet=mywallet getwalletinfo
bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass -rpcwallet=mywallet listtransactions
```

4) Example RPC inspection commands (sample outputs abbreviated):

```bash
bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass getblockchaininfo
# => { "chain": "regtest", "blocks": 103, "headers": 103, ... }

bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass getrawtransaction <txid> 1
# => { "txid": "...", "vin": [...], "vout": [...] }

bitcoin-cli -regtest -rpcuser=rpcuser -rpcpassword=rpcpass getblock <blockhash>
# => { "hash": "...", "height": 10, "tx": ["txid1","txid2",...] }
```

5) Sample log snippets captured during runs (abbreviated):

```
# wallet creation
{"walletname":"mywallet","warning":""}

# generatetoaddress output (JSON array of generated block hashes)
["00000000...","00000000...",...]

# gettransaction example (wallet-level)
{"amount":50.00000000,"confirmations":101,"txid":"...","details":[{"address":"...","amount":50.00000000,"category":"generate"}]}
```

These commands were executed from user-space shells with `bitcoind` and `bitcoin-cli` pointing to the regtest datadir and the micromamba-managed runtime libraries when needed.
