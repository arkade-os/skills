---
name: arkade-contract
description: >
  Spend any Arkade contract on mutinynet. The page subscribes,
  ContractManager writes, and the screen reads the repository after
  vtxo_received and vtxo_spent. Use after covenant-viz, for
  programFromArtifact and @arkade-os/sdk. Do not use for the product
  decision, the picture, the UI, or regtest.
---

# Spend any Arkade contract

This skill is used from a fresh project. The artifact is produced by the `writing-arkade-programs` skill (`arkadec` `0.3.0` from [arkade-os/compiler](https://github.com/arkade-os/compiler), or `@arkade-os/sdk/compiler` with `@arkade-os/compiler` `0.3.0`). `covenant-viz` has already drawn the transactions. This skill spends a contract made from that committed JSON. The same steps cover any contract. Function names on `contract.functions` are the function names in the `.ark` file. Spend the outputs that function checks. If the transaction omitted one, regenerate the README. Do not add an output the function does not check. When the spend is not exact and the function does not pin `tx.numOutputs`, the change `.change(script)` adds is drawn unconstrained.

Pull the SDK. It is not already in this project.

```bash
pnpm add @arkade-os/sdk
```

`@arkade-os/sdk` 0.5.26 or later is that package. `arkade.programFromArtifact` reads the `arkadec` artifact. It is not a separate named export. Do not clone the SDK, and do not pin an older tarball.

## Ownership

- `ContractWatcher` emits `vtxo_received` and `vtxo_spent`. It does not write repositories and it does not read output state from the indexer.
- `ContractManager` is the only writer of contract and output rows. It subscribes to the watcher and fetches fresh outputs from the indexer.
- `Wallet` and `ReadonlyWallet` read balance and outputs from repositories. Indexer sync goes through the manager.
- Repository interfaces carry `readonly version`. `ContractRepository` is version 4. Version 2 added `Contract.watch` (a row with no value is watched). Version 3 removed the unpaged `getContracts`; implementations provide `getContractsPage`. Version 4 added `Contract.scope`, which an implementation stores and filters on in `getContractsPage`. A new field bumps that version in the interface and every implementation (`inMemory`, `indexedDB`, `sqlite`, `realm`).
- The wallet owns keys. Ask `wallet.getNextSigningDescriptor()` and `wallet.signerForDescriptor(descriptor)`. Do not call `randomSecretKey()` for a signing key, and do not branch on wallet type.

## Load the artifact

Artifacts from compiler `0.1.0` and later need SDK 0.5.15 or later. That release added [ts-sdk#1266](https://github.com/arkade-os/ts-sdk/pull/1266) (operator key and exit delay), [ts-sdk#1271](https://github.com/arkade-os/ts-sdk/pull/1271) (nested arrays, `AssetGroupInput` and `AssetGroupOutput`) and [ts-sdk#1235](https://github.com/arkade-os/ts-sdk/pull/1235) (`{ contracts }`). Artifacts from compiler `0.2.0` and later need SDK 0.5.21 or later, which links children by the name-free `codeHash`. Compiler `0.3.0` keeps that artifact format, and SDK 0.5.26 is the first whose peer range takes `@arkade-os/compiler` `0.3.x`. SDK 0.5.14 throws one of these before the contract has an address:

- `covenant leaf must sign with the emulator or a tweaked constructor key`
- `'$OPERATOR_KEY' is referenced but not declared in program params`, or the same for `'$OPERATOR_EXIT_DELAY'`
- `debug file needs a functions object`, when `{ contracts }` is passed

If the newest release still throws one, stop and report it. Do not edit the artifact, and do not bind `contract_…` keys by hand.

```ts
import { arkade } from "@arkade-os/sdk";
import artifact from "./contract.artifact.json" with { type: "json" };

const program = arkade.programFromArtifact(artifact, { singleOperatorKey: true });
// When the artifact instantiates child contracts with `new`:
// const program = arkade.programFromArtifact(artifact, { singleOperatorKey: true, contracts: [childArtifact] });
```

Pass `singleOperatorKey: true` for a new contract. Leaving it out is deprecated and reads the artifact as SDK 0.5.17 did. Pass `false` only to derive again an address that was issued that way.

`arkade.programFromArtifact` reads compiler `0.3.0`, `0.2.0` and `0.1.x` artifacts (and keeps reading `0.1.0-rc.1` artifacts) while preserving the compiler's opcodes. An artifact `functions` array is not a `Program`; `parseProgram` rejects it and points here. `formatVersion`, when present, is 1. Ignore `updatedAt` when diffing artifacts. Pass a build's debug file as `{ debug }` (or bare `debug`) to attach `sourceMap` entries. To compile `.ark` sources directly in JS/TS, import `compile(input, { singleOperatorKey: true, contracts, debug })` from `@arkade-os/sdk/compiler` with the optional peer `@arkade-os/compiler` (`0.3.0`); it returns `{ program, artifact, contracts, debug?, diagnostics }`, where `contracts` holds the artifacts of the children the source instantiates. Recompiling a program with a newer compiler, `0.2.0` to `0.3.0` included, can change its Arkade Script and therefore the address of a contract made from it; stored contracts keep the `Program` they were created with.

Compiler `0.1.0` and later emit `<OPERATOR_KEY>`, `<OPERATOR_KEY:fn>`, and `<OPERATOR_EXIT_DELAY>`. `programFromArtifact` reads `<OPERATOR_KEY>` as the `operatorKey` param and `<OPERATOR_EXIT_DELAY>` as `OPERATOR_EXIT_DELAY`. With `singleOperatorKey: true`, `<OPERATOR_KEY:fn>` is the operator's signer key tweaked by the function's Arkade Script, which the operator runs before it cosigns. With `false`, `programFromArtifact` expands `<OPERATOR_KEY:fn>` into `<OPERATOR_KEY>` plus `<EMULATOR_KEY:fn>` (or `<EMULATOR_KEY:fn>` alone in a function with a CSV delay, without duplicating `<OPERATOR_KEY>` if it is already present), as contracts from SDK 0.5.17 and earlier were built. `OP_MERKLEBRANCHROOT` is the canonical opcode name (`OP_MERKLEBRANCHVERIFY` remains an encode alias). `checkTime` is `OP_CHECKTIME`.

When a program instantiates child contracts with `new`, pass the artifact of every child program it uses, directly or transitively, as one flat array in any order, in `options.contracts` on `programFromArtifact` or `compile`. The SDK recomputes each child's `codeHash` and checks it against the parent's `contracts` pin. It accepts both forms: `0.2.0` and later hash a copy with every identifier renamed by position, so a child links whatever its `contractName`, and `0.1.x` hashes compact JSON excluding `source`, `compiler`, `updatedAt`, `fingerprint`, and `codeHash`, in `arkadec`'s own key order. Keep the JSON `arkadec` wrote verbatim without reordering keys (for example, do not round-trip child artifacts through Postgres `jsonb`), or `codeHash` verification fails. Pre-`0.1.0` parent artifacts without `contracts` pins are refused. `client.contract()` compiles each child with the contract's `operatorKey`, `emulatorKey`, and `client.operatorExitDelay` from only the parent's mapped values (a child's `user` never falls back to the client's identity key), recurses for grandchildren, and binds each `contract_…` `bytes32` parameter to that child's 32-byte witness program automatically. Do not pass `contract_…` by hand; a mismatched value throws.

`older(operatorExitDelay)` is the exit path. Compiler `0.1.0` and later emit `<OPERATOR_EXIT_DELAY>` (older artifacts emit `<SERVER_EXIT_DELAY>`). That name is not a constructor parameter. Do not declare `exit` or `exitDelay`, and do not pass one. `arkade.programFromArtifact` reads both as `OPERATOR_EXIT_DELAY` and binds the CSV as a sequence. `client.contract()` fills it from `getInfo().unilateralExitDelay`, as the BIP68 sequence, the same way an omitted `operatorKey` is filled from `client.operatorKey`. A different value is refused. A seconds delay that is not a multiple of 512 is refused. Do not change `csv.type`. If the installed SDK rejects `<OPERATOR_EXIT_DELAY>` or leaves `$OPERATOR_EXIT_DELAY` undeclared, that package is behind compiler `0.1.0`. Do not put the delay back in the constructor.

A constructor `int` in `older(name)` is a different spending path, for a delay that varies per instance. The artifact pushes that integer raw. Pass the BIP68 sequence. A literal sequence already in the artifact is decoded with `sequenceToTimelock`. Leave every other opcode alone.

## Open a session

```ts
import { Arkade, InMemoryContractRepository, networks } from "@arkade-os/sdk";

const client = await Arkade.connect({
    service: {
        operatorUrl: "https://mutinynet.arkade.sh",
    },
    storage: {
        contractRepository: new InMemoryContractRepository(),
    },
    network: networks.mutinynet,
});
```

`service` resolves the operator, the indexer, and Esplora. Add `emulatorUrl` only to spend a contract built on a separate emulator's key, such as one made with SDK 0.5.17 or earlier. `storage` builds the contract manager this client owns, including the chain tip. `client.dispose()` stops that manager. A manager built by hand has to pass `chainTip` from the onchain provider. Without a tip, a height-typed lock reads as unsatisfied.

Mutinynet is the default session: `https://mutinynet.arkade.sh` for the operator and the indexer, `https://mempool.mutinynet.arkade.sh/api` for Esplora, and `https://explorer.mutinynet.arkade.sh/` for the Arkade explorer. That build has no local faucet and no zeroed fees.

Leave `identity` off when this session only watches, or spends through functions that do not need a local signer. `ReadonlyWallet` is the wrong stand-in: it requires a pubkey and then watches that pubkey's scripts. Pass `identity` only when a function needs this session to sign.

A `Wallet` already owns a manager and both repositories. Pass `contractManager: await wallet.getContractManager()` and omit `storage`. Passing both throws. Do not construct a second manager beside the wallet and write the same scripts through both.

`client.operatorKey` is the operator key from `getInfo`. It is part of the taproot tree. It is not a parameter that the `.ark` file declares. `client.emulatorKey` is the 33-byte key a new contract's Arkade Script signs with: the operator's `signerPubkey` from that same `getInfo`, unless `emulatorPubkey` overrides it. `client.isOperatorKey(contract.keys.emulatorKey)` says whether the operator runs a contract's Arkade Script itself. When it is false, the contract was built on a separate emulator's key and its spends need `emulatorUrl`.

## Constructor arguments

`client.contract(program, args)` stores these in the taproot tree. Match the Arkade header.

| Arkade type | Pass |
| --- | --- |
| `pubkey` | `await key.xOnlyPublicKey()`, 32 bytes |
| `bytes32` hash | `sha256(preimage)`. The signer signs the preimage |
| `ScriptPubKey` | `{ program, version }` (or `"name.program"` and `"name.version"`), with `version: 1n` for Taproot |
| `int` amount | satoshis, as `bigint` |
| `int` time | the clock that function reads |
| `bool` | `0` or `1` |
| `AssetId` | `{ txid, gidx: groupIndex }` (or `"name.txid"` and `"name.gidx"`), from `AssetId.fromString` |
| `AssetGroupInput` / `AssetGroupOutput` | `{ type, index, amount }` (`int`s, or `"name.type"`, `"name.index"`, `"name.amount"`) |
| `T[n]` / `T[a][b]` | nested arrays (e.g. `[[1n, 2n], [3n, 4n]]`) or flattened dotted names outermost index first (`"grid.0.1"`) |
| `<CONTRACT:...>` | derived automatically from `options.contracts`; do not pass by hand |

Structs (including structs containing nested arrays and arrays of structs) and nested fixed-size arrays flatten outermost index first (`grid.0.0` … `grid.1.2`) and can be passed whole by source name in `client.contract(program, args)` or by flattened dotted names. User structs cannot shadow built-in struct names (`AssetId`, `Outpoint`, `ECPoint`, `ScriptPubKey`, `AssetEntry`, `AssetLookup`, `AssetGroupInput`, `AssetGroupOutput`, `G2Point`).

An address decodes with `ArkAddress.decode`. `vtxoTaprootKey` is the 32-byte program for `"name.program"`. `pkScript` is what a spend pays: `OP_1` in front of those 32 bytes, hex `5120…`. The manager subscribes to that script. A key you hold becomes the same pair through `new DefaultVtxo.Script({ pubKey, serverPubKey: client.operatorKey, csvTimelock: { type: "seconds", value: client.operatorExitDelay } })` on mutinynet: `tweakedPublicKey` is the program, `pkScript` is the payment script. `csvTimelock.type` is `"blocks"` when `client.operatorExitDelay` is below 512.

A function argument of type `ScriptPubKey` is one call argument, `{ program, version }`, not the two names a constructor takes. It is not the `pkScript` either.

A receive address is where a spend pays. It does not replace a `pubkey` argument.

If the program declares `operatorKey` or `user` and the caller omits them, `contract()` fills the client's operator key and the identity key. Explicit args win. `OPERATOR_EXIT_DELAY` is reserved the same way `operatorKey` is. `contract()` fills it from the operator. Do not pass an exit delay. A program built by SDK 0.5.15 or earlier declares `server` and `SERVER_EXIT_DELAY` instead, and `contract()` binds either name. Instantiated `<CONTRACT:…>` keys are also filled automatically from `options.contracts`; a child contract's `user` never falls back to the client's identity key.

## Spend

```ts
const contract = client.contract(program, args);
const [coin] = await contract.getUtxos();
if (!coin) throw new Error("No spendable contract coin is available");

await contract.functions
    .spend({ arkadeScript: [/* arguments, in source order */] })
    .from(coin)
    .to(destination.pkScript, coin.value)
    .send();
```

`.from` / `.to` / `.send()` talks to the operator and signs with the session identity. Every spend goes to `operatorUrl`, and the operator runs a function's Arkade Script before it cosigns. Only a contract built on a separate emulator's key sends a spend through a function with Arkade Script to `emulatorUrl`. Call whichever function the artifact declares, with one object that groups its arguments by the witness they fill. `arkadeScript` holds the arguments of its Arkade Script. `tapscript` holds the arguments of its tapscript other than signatures, which are PSBT signatures that `send()` adds for the session identity. A function with both halves is one call, which can fill both lists. Each list takes one argument per source parameter, in source order, and a struct goes in whole. Leave out a list with no arguments, and call a function with no parameters with no arguments. A positional call throws. Outputs have to satisfy that function's `tx.outputs[i]` checks: value, script, and any asset amounts. `.to` takes the 34-byte `pkScript`.

`.fund(coins)` adds inputs after the contract coin, signed with the client identity. `.withAsset(spec)` moves an asset group. `.change(script)` is required when the spend is not exact.

`.build()` assembles without broadcasting. `.build()` and `.send()` throw when the path has `older`: the offchain builder would create a fresh checkpoint. That exit spends the unrolled onchain output. Take `contract.leafScript(index)`, set the input sequence to that path's CSV sequence, sign input 0 with each required key, and broadcast that transaction.

## Pay an onchain address

A contract coin is offchain. A bitcoin address is paid by a batch, a collaborative exit, and a page that joins that batch itself stays open until it is signed. With an Executor the page only makes an offchain payment, to an Arkade address that already names the payee, and the executor exits that coin in its next batch. This takes a `Wallet` created with `executorProvider: new RestExecutorProvider(url)` and an executor that lists the `collab_exit` template the SDK names, v0.0.9 or later. `arkade-executor` describes that template.

```ts
import { createDefaultPaymentRouter, COLLAB_EXIT_RAIL } from "@arkade-os/sdk";

const router = createDefaultPaymentRouter(wallet);
const quote = await router.route({ raw: "tb1q…", amount: 50_000 });
const handle = await quote.send();
handle.subscribe(({ status, result, error }) => {
    // "sent": the exit coin is funded. Store result.txid and result.contractAddress.
    // "settled": the executor exited it. "failed": the wallet took the coin back.
});
```

- `quote.railId` is `COLLAB_EXIT_RAIL` when the executor takes the payment. The router leaves it to `onchain`, the exit the page attends, for a wallet without an executor, an address that is not segwit, an amount under 546 sats or outside the operator's `utxoMinAmount` and `utxoMaxAmount`, coins that cannot cover the amount plus the fee offchain, and a payment the wallet's onchain coins can make at once. Only coins that expire more than 75 minutes after the send count, so that a coin the executor does not exit can still come back.
- `quote.fee` is the operator's fee at the time of the quote, and `quote.total` is what leaves the wallet. The executor takes the fee it is actually charged out of that coin, up to twice the quoted fee, or the quoted fee plus 500 sats when that is more. The payee gets `amount` at the quoted fee, less when the fee rose, and never under `quote.minAmount`. `router.remove(COLLAB_EXIT_RAIL)` keeps every exit on `onchain` when the amount must be exact.
- `sent` is not paid. `settled()` waits for the batch, or over an hour when the exit fails: unblock the screen on `sent`, or pass `timeoutMs`. `failed` carries a `CollabExitReturnedError`: the coin is back in the wallet, and the payee was not paid.
- After a reload the handle is gone. `(await wallet.getExecutorManager()).collabExitStatus(contractAddress, txid)` answers `pending`, `exited` or `returned`, with the txid of the batch or of the return. `pending` is not known yet: the coin may still exit, so do not pay again.
- A contract's own spend pays the same way. `registerCollabExit(destination, { maxFee })` on the executor manager returns the exit `address`, and `.to(ArkAddress.decode(address).pkScript, value)` pays it. Check `supportsCollabExit()` first. The fee, at most `maxFee`, comes out of that coin, so send the payout plus the fee, and keep the payout at or above the operator's `utxoMinAmount`. The wallet's identity key owns the exit coin: a running wallet sends one that was not exited after an hour back to `wallet.getAddress()`. So the wallet that registers is the one a failed exit returns to. When a contract pays someone else, their wallet registers and hands over the address.

## Watch

```ts
const contract = client.contract(program, args);
const received = await contract.on("vtxo_received", (event) => {
    // funded. event.vtxos
});
const spent = await contract.on("vtxo_spent", (event) => {
    // a function ran; the spending path says which
});
await contract.on("connection_reset", async () => {
    await contract.getVtxos();
});
```

`on` registers the contract, then listens. It does not replay coins already stored. After `on`, and on every `connection_reset`, read `getVtxos()`. That list includes spent coins. `getUtxos()` is the spendable subset and drops spent and unrolled coins. An empty `getUtxos()` does not mean the contract was never funded. The spent coin arrives on `vtxo_spent`. Its `spentBy` is the spending transaction. `received.off()` stops that one handle.

The page subscribes. `ContractManager` is the writer. The screen reads the repository after that first read, and after `vtxo_received` and `vtxo_spent`. A reload that still shows 0 for a coin the indexer has is a failed test.

`register({ label })` is the same write `on` performs. It stores the program, constructor args, the operator key and `emulatorKey`, and adds `pkScript` to the manager's one subscription. Do not also call `indexer.subscribeForScripts`. The same script again is a no-op and does not refetch history. If the first fetch fails, backfill with `client.contractManager.refreshVtxos({ scripts: [row.script], after: 0 })`, where `row` is what `register()` returned.

The indexer coin at txid:vout is the position. `isSpent` false means open. `spentBy` is the spend. Constructor arguments are not on the transaction. `arkade.ArkadeContract.fromContract(client, row)` rebuilds from that stored row, so the address stays the one that was funded after a signer rotation or a change of the exit delay; persisted rows store only the resolved `bytes32` child keys, so `fromContract` restores without child artifacts. A second page with no shared storage gets the outpoint, the artifact (plus any child artifacts it instantiates, passed via `programFromArtifact(artifact, { singleOperatorKey, contracts })` in the mode the first page used), and those recorded arguments, then `register()` and `refreshVtxos`. A fresh `client.contract(program, args)` binds this session's operator key and exit delay (including for linked child contracts), which produces a different address when either changed. After a signer rotation or an exit-delay change, restore from the stored row with `fromContract` instead. Copying the wallet repository is not the restore. `wallet.restore()` still cannot derive the script from a seed.

Leave `metadata.genericallySpendable` unset unless this contract's coins are safe in a generic wallet send. The arkade handler treats anything but explicit `true` as not generically spendable, and `createContract` is first-writer-wins for that script.

Do not poll Esplora for a virtual transaction id. `GET /api/tx/<virtualTxid>` is 404. Ask Mempool only about a transaction that is onchain: one that has been unrolled, or a batch's commitment transaction, which is what pays the address of a collaborative exit. On mutinynet that Esplora API is `https://mempool.mutinynet.arkade.sh/api`. The Arkade explorer is `https://explorer.mutinynet.arkade.sh/`.

`checkTime` reads the operator's enclave clock, in unix seconds. `older(operatorExitDelay)` has not started before unroll. The delay is `client.operatorExitDelay`, the operator's `unilateralExitDelay`. The session fills `<OPERATOR_EXIT_DELAY>`. Do not pass it.
