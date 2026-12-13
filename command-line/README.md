# Command line

The kit's programs, with the help each one prints (version 0.1.0). The guides walk through them in order: [checking your addresses](../guide/checking-your-addresses.md), then [migrating](../guide/migrating.md), and the [custodian mode](../guide/custody.md). Building them from source: see the [repository](https://github.com/btcmigrationkit/btc-migration-kit#readme).

## bmk

```
Classifies Bitcoin outputs under BIP 362 (output public key exposure). Offline: reads local files only.

Usage: bmk <COMMAND>

Commands:
  scan        Classify the unspent outputs of descriptors, extended public keys or address lists
  vectors     Run the BIP 362 test vectors
  report-pdf  Write the PDF of a report (the same report always gives the same bytes; a report whose digest does not match is refused)
  plan        Plan the migration of the exposed outputs of a report to fresh hash-committed destinations
  psbt        Write the PSBT of each transaction of a plan for a signer, with its QR parts
  finalize    Verify the signers' answers and hold the finalized transaction to the plan before broadcast
  after       Verify on chain, from a report before and a report after, that the migration happened
  help        Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version

Exit codes: 0 report written, 1 internal error, 2 usage error, 3 input refused, 4 facts refused or for another network, 5 report not written, 6 a test vector failed, 7 a check before or after broadcast failed.
```

### bmk scan

```
Classify the unspent outputs of descriptors, extended public keys or address lists

Usage: bmk scan [OPTIONS] --facts <PATH> --network <NETWORK>

Options:
      --facts <PATH>             Chain facts file (format chain-facts/1, see docs/FACTS-FORMAT.md)
      --network <NETWORK>        Network: bitcoin, testnet, testnet4, signet or regtest
      --descriptor <DESCRIPTOR>  A public output descriptor (repeatable)
      --descriptor-file <PATH>   A file of descriptors, one per line, or Bitcoin Core listdescriptors output (repeatable)
      --xpub <KEY>               An extended public key, BIP 32 or SLIP-132, optionally with a [fingerprint/path] origin (repeatable)
      --addresses <PATH>         A file of addresses, one per line (repeatable)
      --gap-limit <N>            Consecutive unused scripts to derive past the last used one, per ranged descriptor (1 to 100000) [default: 20]
      --disclosed-xpub <KEY>     Declare an extended public key as given to a third party (repeatable)
      --signed-message <PATH>    Declare a published BIP 137 signed message, armored (repeatable)
      --out <PATH>               Where to write the JSON report; standard output when absent or "-"
  -h, --help                     Print help
```

### bmk vectors

```
Run the BIP 362 test vectors

Usage: bmk vectors [OPTIONS]

Options:
      --reference <PATH>  Path to test_vectors.json of the BIP 362 reference implementation
  -h, --help              Print help
```

### bmk report-pdf

```
Write the PDF of a report (the same report always gives the same bytes; a report whose digest does not match is refused)

Usage: bmk report-pdf --report <PATH> --out <PATH>

Options:
      --report <PATH>  The JSON report written by `bmk scan`
      --out <PATH>     Where to write the PDF
  -h, --help           Print help
```

### bmk plan

```
Plan the migration of the exposed outputs of a report to fresh hash-committed destinations

Usage: bmk plan [OPTIONS] --report <PATH> --facts <PATH> --network <NETWORK> --destination <DESCRIPTOR> --fee-rate <SAT_PER_VB> --max-fee <SATS> --out <PATH>

Options:
      --report <PATH>             The JSON report `bmk scan` wrote for the wallet (its digest is checked)
      --facts <PATH>              The chain facts that report was computed from; a complete history proves a destination fresh
      --network <NETWORK>         Network: bitcoin, testnet, testnet4, signet or regtest
      --descriptor <DESCRIPTOR>   A public descriptor of the wallet, as given to `bmk scan` (repeatable)
      --destination <DESCRIPTOR>  The destination: a ranged, hash-committed descriptor (wpkh, sh(wpkh), wsh, sh(wsh), pkh) that the same scan derived. tr() is refused
      --fee-rate <SAT_PER_VB>     The fee rate, in sat/vB
      --max-fee <SATS>            The most one transaction may pay, in sats
      --per-cluster               One transaction per BIP 329 cluster, instead of one for every output
      --include-small             Move outputs of 1,000 sats or less too (they may carry an inscription or a rune)
      --labels <PATH>             BIP 329 labels (JSON lines): the label of an address or of an output is its cluster
      --out <PATH>                Where to write the plan (JSON)
  -h, --help                      Print help
```

### bmk psbt

```
Write the PSBT of each transaction of a plan for a signer, with its QR parts

Usage: bmk psbt [OPTIONS] --plan <PATH> --signer <NAME> --out-dir <PATH>

Options:
      --plan <PATH>       The plan written by `bmk plan`
      --prev-txs <PATH>   The full previous transactions of the plan's inputs, one hex transaction per line (from the person's node: `bitcoin-cli getrawtransaction TXID`). Every input but a Taproot one needs its own: a signer proves the amount of a segwit v0 input only with it
      --signer <NAME>     The signer: coldcard-q, coldcard-mk4, keystone-3-pro, passport, jade, seedsigner, krux, sparrow or bitcoin-core. It decides the PSBT version and the QR code written
      --out-dir <PATH>    The directory to write tx-N.psbt (binary), tx-N.psbt.txt (base64) and the QR parts in
      --policy <PATH>     A custodian's policy (custody-policy/1): the plan must hold to it, the policy and the plan each approved by their quorum, before anything is written
      --approvals <PATH>  The approvals of the policy and of the plan (lines written by bmk-custody approve)
      --log <PATH>        The custodian's audit log: each check and each step is appended to it
  -h, --help              Print help
```

### bmk finalize

```
Verify the signers' answers and hold the finalized transaction to the plan before broadcast

Usage: bmk finalize [OPTIONS] --plan <PATH> --psbt <PATH> --out <PATH>

Options:
      --plan <PATH>       The plan written by `bmk plan`
      --transaction <N>   Which transaction of the plan (tx-N) [default: 0]
      --psbt <PATH>       The PSBT `bmk psbt` wrote for it (tx-N.psbt)
      --answer <PATH>     A signer's answer (repeatable, one per cosigner): a PSBT file, base64 or hex, or UR or BBQr parts one per line
      --out <PATH>        Where to write the finalized transaction (hex), for `testmempoolaccept` then broadcast
      --policy <PATH>     A custodian's policy (custody-policy/1): the plan must hold to it, the policy and the plan each approved by their quorum, before anything is written
      --approvals <PATH>  The approvals of the policy and of the plan (lines written by bmk-custody approve)
      --log <PATH>        The custodian's audit log: each check and each step is appended to it
  -h, --help              Print help
```

### bmk after

```
Verify on chain, from a report before and a report after, that the migration happened

Usage: bmk after [OPTIONS] --plan <PATH> --before <PATH> --after <PATH>

Options:
      --plan <PATH>            The plan written by `bmk plan`
      --before <PATH>          The report `bmk scan` wrote before the migration (the one the plan was made from)
      --after <PATH>           A report `bmk scan` wrote after the migration's transactions confirmed
      --min-confirmations <N>  The confirmations each planned output needs [default: 6]
  -h, --help                   Print help
```

## bmk-facts

```
error: usage: bmk-facts light|esplora|wallet|full|index-sync|index-tables|filter-build|filter-manifest|filter|utxos|tables|electrum-tip ... (see bmk-facts --help)
```

## bmk-custody and bmk-api

Their commands and options are described in the [custodian mode](../guide/custody.md) guide and the [local API](../developers/README.md) reference.
