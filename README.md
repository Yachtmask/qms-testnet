# QMS testnet

What you need to run a node on the QMS testnet (chain ID 19480). A node is a pair of
clients, connected over the Engine API as on any post-merge Ethereum network: the
execution client is QMS's fork of Reth, and the consensus client is Casimir, QMS's fork
of Lighthouse. This repository is published automatically with each network release;
its contents are regenerated each time.

```
openssl rand -hex 32 > jwt.hex    # shared by the two clients, never by two nodes
docker compose up -d
```

`compose.yaml` runs the client builds the network runs, from `ghcr.io/qmsfinance/qms-testnet/`.

| File in `metadata/` | Use |
|---|---|
| `genesis.json` | reth `--chain` |
| `config.yaml`, `genesis.ssz`, `deposit_contract_block.txt` | casimir `--testnet-dir` |
| `el_boot_nodes.txt` | reth `--bootnodes`, comma-joined |
| `cl_boot_nodes.txt` | casimir `--boot-nodes`, comma-joined |
| `client_tags.txt` | the client builds the network runs: `ghcr.io/qmsfinance/qms-testnet/{reth,casimir-node}:<tag>`, also `:latest` |
| `casimir_flags.txt` (only when present) | extra casimir flags every node must pass |
| `el_genesis_block_hash.txt` | block 0: `eth_getBlockByNumber 0x0` on your node must return it |

## Version

This bundle recommends Casimir v0.2.1 (`bb36afd9e7`) and reth v2.11.0-qms.1 (`868b200a11`). Every change to what
it recommends is a [release](https://github.com/qmsfinance/qms-testnet/releases), which says what changed
and whether upgrading is required or recommended. To be notified, watch this repository
with *Custom > Releases*.

## Upgrading

Check out the release's tag, then compare block 0 of your running node with the bundle's:

```
git fetch --tags && git checkout <release tag>
curl -s localhost:8545 -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_getBlockByNumber","params":["0x0",false]}' | jq -r .result.hash
cat metadata/el_genesis_block_hash.txt
```

- No `0x` hash from `curl` (empty or `null`): your node is not answering. Delete
  nothing, and fix that first.
- Same hash: `docker compose up -d --force-recreate`. Both datadirs are kept.
- Two different hashes: the network was restarted from a new genesis since your node
  started, and its data belongs to the old chain. `docker compose down -v` deletes both
  datadirs, then `docker compose up -d`.
