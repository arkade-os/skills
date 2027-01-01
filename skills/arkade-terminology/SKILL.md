---
name: arkade-terminology
description: >
  Arkade's vocabulary: current terms, the deprecated "Ark"-era terms and their
  replacements, framing, and which sources describe Arkade. Use when writing or
  reviewing anything that mentions Arkade (READMEs, docs, code comments, doc
  comments, CLI help, log and error messages, UI text, changelogs, commit
  messages, PR and issue text), when naming new code that works with Arkade, or
  when code, users or sources say ASP, Ark server, round, VTXO, arkoor, refresh,
  delegatee, forfeit leaf, corridor, operator-enforced input or "Ark protocol".
---

# Arkade Terminology

Arkade enforces programmable spending conditions on Bitcoin outputs. Every Arkade transaction is a Bitcoin transaction, and every Arkade output is a Bitcoin output whose spending conditions the operator checks before it signs. Applications can also execute transactions offchain, as virtual outputs that settle on Bitcoin in batches. Arkade works on Bitcoin today with Taproot, without consensus changes, and it also includes the Arkade Assets metaprotocol and the Arkade Intents communication standard. Ark Labs builds it, and the official code is in the [arkade-os](https://github.com/arkade-os) and [ArkLabsHQ](https://github.com/ArkLabsHQ) GitHub organizations.

Arkade's early research circulated under the name "Ark", and other teams have shipped unrelated protocols under that name. As a result, sources and older code mix in terms that Arkade no longer uses, or that mean something else. Two sections below are hard rules: Deprecated Terms and Source Boundaries. Apply the rest with judgment.

## Scope

These rules cover prose about Arkade and the names that your task adds. Prose includes READMEs, docs, code comments, doc comments, CLI help, log and error messages, UI text, changelogs, commit messages, and PR and issue text. Text about another system keeps that system's words: a "UTXO" in an onchain wallet library is not an Arkade term.

**Anything that a reader types or a program parses keeps its spelling.** That covers identifiers, API paths, wire fields, JSON keys, CLI commands and flags, config keys, environment variables, and stored values. Renaming one breaks its callers, so keep the name and mention it in your summary, unless the task asks for the rename. Put the name in code font and use the current term around it: "`getVtxos()` returns the wallet's virtual outputs". An event such as `vtxo_received` keeps its name, and a comment on its handler says "output".

If a source or a user says a deprecated term, translate it once, then use only the current term. Don't comment on the rename.

## Deprecated Terms

Never use these terms in prose.

| Deprecated | Use instead |
|---|---|
| "Ark service provider", "ASP", "Ark server", "Ark node" | "the operator" |
| "round" | "batch swap" or "signing round" |
| "round transaction" | "commitment transaction" |
| "Ark address" | "address" ("Arkade address" only where you must tell it apart) |
| "Ark transaction", "Ark tx", "out of round transaction", "arkoor" | "transaction" ("Arkade transaction" only where you must tell it apart). Say "virtual transaction" or "onchain transaction" when the kind matters. "Arkade transaction" covers both kinds, so never use it to mean a virtual transaction. |
| "refresh", "refreshing" (of virtual outputs) | "renew", "renewal" |
| "VTXO", "UTXO" | "output". Say "virtual output" only for an output that exists only in a virtual transaction, and "onchain output" only where you must tell the two apart. "Bitcoin output", "virtual transaction output" and "unspent transaction output" are fine too. |
| "virtual mempool" | "offchain execution" for the feature, "virtual outputs" for what it runs on |
| "delegatee" | "an executor", lowercase: a service that renews, boards and claims for an owner. It runs alongside the operator, not inside it, and anyone can run one. Say "the executor" only for a specific one, such as the one at a wallet's `executorUrl`. "Delegate" and "delegation" stay. |
| "Arkade Script function", "Arkade function", "operator-enforced function", "operator-enforced spend", "operator-enforced path", "emulator-enforced path", "functions the operator enforces", "path with Arkade Script", "path's Arkade Script" | "a function with operator-enforced conditions", or "a function with Arkade Script" |
| "Bitcoin-enforced", "consensus-enforceable", "Tapscript function", "Bitcoin-enforceable function", "purely Bitcoin-enforceable" | "Bitcoin-enforceable conditions": "a function with only Bitcoin-enforceable conditions", or "a function with no Arkade Script". For the modifier, "a `tapscript` function". |
| "spend path", "covenant path", "covenant leaf", "tapscript leaf", "leaf" for a way to spend, "function" for a raw Tapscript leaf | "spending path", or "path" |
| "forfeit leaf", "forfeit path", "forfeit closure", "forfeit function", "intent leaf" | "collaborative path", or "the spending path a proof signs with". "Forfeit transaction" stays. |
| "Arkade Script input", "covenant input", "emulator input", "operator-enforced input", "program input" | "contract input": an input spent through one of a contract's paths, with the contract, the path and its arguments. Where the Arkade Script matters, say "a contract input spent through a function with Arkade Script". |
| "corridor", "corridor route", "corridor swap", and v1 pair strings such as `arkade:BTC`, `lightning:BTC`, `onchain:BTC` or `ethereum:<token>`, joined by `->` or `↔` | "a route with one endpoint outside Arkade". Say "a Lightning route" or "an onchain route" when that is the endpoint. Each side of a pair is a CAIP-19 id: `arkade:bitcoin/slip44:0` (BTC within Arkade), `bolt11:bitcoin/slip44:0` (Lightning), `bitcoin:bitcoin/slip44:0` (onchain), `arkade:bitcoin/asset:<asset-id>` (an Arkade asset), `eip155:<chain-id>/erc20:<address>`. A pair is two ids joined by `->`. Quote a v1 string, or `corridors`, only as a config key the reader must type. |

## Code Names in Prose

Code often keeps older names. Use them exactly as they are defined, and use these terms in the prose around them.

| In code | In prose |
|---|---|
| `Vtxo`, `getVtxos`, `VtxoManager`, `vtxo` in a flag or field | "output", or "virtual output" for an output that exists only in a virtual transaction |
| `utxo` in a name | onchain output |
| `round` in a name | batch, or batch swap |
| `arkd` | "the Arkade operator", then "the operator". Keep `arkd` for the binary, container or repository. |
| `Proof`, and its deprecated alias `Intent` | a proof |
| `RegisterIntent` and `DeleteIntent` in the operator's API | a batch registration request, and deleting a batch registration |
| `unilateral`, `unilateralExitDelay` | the exit path, an exit, the exit delay |
| `forfeit` names, such as `forfeitTapLeafScript` | collaborative path |
| `server` in a key name, such as `serverPubkey` | the operator's public key |
| `emulatorPubkey`, `emulatorKey` | the operator's key, or the operator's signer key, for a new contract. "The emulator key" only for a separate emulator: the standalone one that contracts from `@arkade-os/sdk` 0.5.17 or earlier commit to, or a custom one a contract names. |
| `emulatorUrl` | the URL of a separate emulator. Mention it only where a contract needs such an emulator. |
| `maker*` fields of the swap contract, such as `makerPkScript` | contract positions, never roles |
| `inputs` in a compiler artifact | the function's parameters |
| "Arkade Script function" and "tapscript function" in `arkadec` messages | a function with Arkade Script, and a `tapscript` function |
| `corridors` in solver config or SDK options | a route with one endpoint outside Arkade |

## Source Boundaries

Arkade is not a variant of "Ark protocol". Unless the task is to compare against them, don't use these as sources for Arkade:

- ark-protocol.org
- Bitcoin Optech's Ark topic page
- clArk ("Covenant-less Ark") materials
- Delving Bitcoin posts that use "Ark protocol" as a stand-in for Arkade
- Generic Bitcoin L2 explainers or comparisons

Don't assume that their mechanics, covenant behavior or operator models apply to Arkade. Use the [Arkade docs](https://docs.arkadeos.com), with its [glossary](https://docs.arkadeos.com/learn/glossary) and [page index](https://docs.arkadeos.com/llms.txt), and the official repositories. If no Arkade source supports a claim, say "Not specified in Arkade sources", and don't fill the gap from another protocol.

Define Arkade on its own terms, as if the reader has never heard of "Ark protocol". Never write "unlike Ark protocol".

## Core Terms

- **The operator** cosigns every collaborative spend and coordinates batch settlement. An exit path needs no signature from the operator. As cosigner, it refuses to sign a spend of a virtual output that is already spent. There is one operator: always say "the operator", never "operators" or "an operator", and say "the Arkade operator" at first mention. Anyone can run one in regtest for testing, but never suggest running one on mainnet.
- **The emulator** is the part of the operator that runs Arkade Script. Never present it as a separate party, a second cosigner, or a check on the operator: a sentence about who cosigns says "the operator". The key that cosigns a new contract's Arkade Script is "the operator's key" or "the operator's signer key". Name the emulator, or `emulatorUrl`, only where a developer meets a separate emulator.
- **A virtual output** is an output of a **virtual transaction**: a complete Bitcoin transaction that hasn't been broadcast. "Virtual" means only that. Contracts work onchain too, Arkade Script included, so a contract's coin is an "output" unless it exists only in a virtual transaction. In an offchain spend, a **checkpoint transaction** spends each input, and the virtual transaction spends the checkpoints and creates the new outputs.
- **A batch swap** settles virtual outputs on Bitcoin. Its **commitment transaction** swaps outputs atomically in three flows: **boarding** (onchain to virtual), **renewal** (virtual to virtual) and **offboarding** (virtual to onchain). That transaction creates one **batch output**, and a presigned tree of virtual transactions splits it into the settled virtual outputs. Call the whole mechanism "the batch swap system".
- **A proof** is a signed PSBT that carries a message. Its inputs are Bitcoin outputs, its signature proves control of them, and its message says what to do with them. It is a BIP322-style transaction, invalid on purpose so that it can never be broadcast. A proof authorizes an **operator request**, which is named for what it asks: a **batch registration request** joins the next batch for boarding, renewal or offboarding. **"Intent" means Arkade Intents only**, so never call a proof or a request an "intent" or a "settlement intent".
- Every spending path of a contract, or of the default script, is one of two types. A **collaborative path** needs the operator's signature and has no CSV delay. An **exit path** waits for a CSV delay and needs no signature from the operator, so after the delay the owner alone can claim the output onchain. The exit path is for emergencies: say "if the operator is unavailable", never "when", and don't present an exit as routine. Say "exit path", or "exit" for the process, not "unilateral exit". Present the exit path as something every output keeps, and mention a contract without one only where it applies.
- **An Arkade asset** is an asset issued within Arkade, through the Arkade Assets metaprotocol, with an id such as `arkade:bitcoin/asset:<asset-id>`. BTC is never one, whether it is within Arkade, onchain or on Lightning, because BTC is not part of the Arkade Assets metaprotocol. Neither is an asset on another chain, such as an ERC-20 token on an EVM chain or an SPL token on Solana. Once a text has introduced Arkade assets, it can call them "assets".

## Contracts and Their Functions

A **program** is a contract's abstract design: its parameters and its functions. Developers write programs, never contracts. A **contract** is a program instantiated with its required arguments, which always include the operator's public key, and it compiles to a Taproot locking script. Its internal key is the NUMS point, so the key path is disabled and every spend, exits included, goes through one of its paths.

A **function** is one way to spend that a program declares, with its parameters, its Tapscript and any Arkade Script. A spend calls one of a contract's functions with an argument for each parameter, as in "a spend through the `release` function". When the contract compiles, the Tapscript of each function becomes a **spending path**, or "path", the technical term for a leaf of the output's script tree. A raw Tapscript leaf, such as one in the SDK's default script, is a spending path too, but never a function. Say "path" where the tree, the witness or the compiled script is the subject, and "spending conditions" for what a spend must meet in general. Where the sentence already says "spend", "path" is enough: "which path the spend used". Keep "leaf" for trees, as in a Taproot leaf, a Merkle leaf or a batch tree's leaf. Taproot's "key path" and "script path" stay, and so do named paths, such as a claim or refund path, or a batch output's sweep path.

Every function has **Bitcoin-enforceable conditions** in its Tapscript. The operator checks them too, and Bitcoin can enforce them alone if need be. A function may also have **operator-enforced conditions** in its **Arkade Script**, which the operator evaluates before the Tapscript runs. Because it cosigns only if they pass, they are never optional to satisfy. Both words describe conditions, never a function or a path. Only a function has Arkade Script: the path it compiles to holds only Tapscript, which checks the operator's key, tweaked by the hash of that script. So a path never has Arkade Script, operator-enforced conditions or a covenant. The operator's signature is a Bitcoin-enforceable condition, never an operator-enforced one.

**Arkade Script** is the low-level script that the operator runs and Bitcoin never runs. It can use Bitcoin Script's opcodes, and it adds **Arkade opcodes** for covenants, custom arithmetic and other signature schemes. Bitcoin consensus doesn't recognize these opcodes, but the operator enforces them by cosigning, so no soft fork is needed. **Arkade Language** is the high-level language that `arkadec` compiles: never call the language Arkade Script. The [emulator README](https://github.com/arkade-os/emulator/blob/master/README.md#supported-opcodes) lists every opcode.

A **covenant** is logic in a function's Arkade Script that constrains the spending transaction, such as its outputs, its other inputs, its assets or its packets. Only Arkade Script has introspection opcodes, so every covenant is part of a function's operator-enforced conditions. A timelock, hash check or signature check in Tapscript is not a covenant. A function can include no covenant, one or several, so never call a function or a path a covenant.

A **contract input** is an input that a transaction spends through one of a contract's paths, with what that path needs: the contract, the path and its arguments. Where the Arkade Script matters, say "a contract input spent through a function with Arkade Script". A function declares **parameters**, and a spend passes an **argument** for each one. Neither is an "input", although a compiler artifact lists parameters under `inputs`.

## Framing

- Present Arkade by what developers build with it: payments, assets, contracts, intents and oracles. The operator and the exit path explain how it is enforced, and the base and offchain execution explain how it executes. Batches are explained inside this frame, never presented as a product.
- The base is an ordinary Taproot output whose spending conditions the operator checks before it cosigns. **Offchain execution**, where virtual outputs settle in batches, is a feature that an application opts into for speed and lower cost per transaction. Its costs apply only to funds held offchain: a payment stays preconfirmed until a batch settles it, a virtual output expires unless it's renewed, and an exit costs more. Never present them as costs of Arkade as a whole. Say "base", never "default", and don't lead with payments or speed.
- Arkade is built directly on Bitcoin, not beside it. Never call it a second layer, Layer 2, sidechain, blockchain, rollup, environment or sidesystem, although "engine" and "extension" are fine. Avoid "scaling solution": it isn't wrong, but scaling isn't Arkade's main use.
- Activity happens "within Arkade" or "inside Arkade", never "on Arkade". Settlement through Arkade Intents can happen "via Arkade" or "through Arkade".
- Don't say "smart contract" or "DeFi". Arkade contracts are Bitcoin-native, stateless and Turing-incomplete, so say "covenants", "transaction introspection" or "spending conditions". Where a source says "smart contract", say "program" for what a developer writes, and "contract" only for a program instantiated with its arguments. Write "account" only for a BIP32 account, and say so: Bitcoin has no account balances.
- "Mainnet" is the production Bitcoin network, never a synonym for "onchain". "Onchain" means executed directly on Bitcoin, on mainnet or a test network, rather than as a virtual output.
- Keep "Bitcoin-backed" for a loan that Bitcoin secures and for an asset that Bitcoin backs 1:1 on another system. Never write "a token pegged to Bitcoin".
- "Onchain", "offchain" and "cosigner" are one word, without a hyphen.
- Transactions spend, consume or create outputs. They never "run on" outputs.

## Arkade Intents

- The participants are the **user** and the **solver**. Never call the solver a "market maker" or a "provider", and never use "maker" and "taker" as roles: the user funds first, and gets the funds back if the solver doesn't fill.
- There are no order types: no limit, market or resting orders, and no order books.
- An RFQ is **published**, so every solver watching the pair sees it, or **addressed**, encrypted to one solver. Never say "open" or "directed". The transport is a **relay** (Nostr), and the protocol is **RFQ Protocol**.
- Never label routes by location: no "within-Arkade", "Arkade-only", "intra-Arkade" or "Arkade-to-Arkade" routes.
- Name each side of a pair by its CAIP-19 id, as in Deprecated Terms. Test networks use `slip44:1` for BTC.
- A route with one endpoint outside Arkade is never a corridor. Say "a Lightning route" or "an onchain route" when that is the endpoint.

## Naming New Code

- Name new things without the "Ark" prefix, and don't swap it for "Arkade": `Address`, not `ArkAddress` or `ArkadeAddress`. Never add a name that starts with the word "Ark", such as `ArkWallet`, `arkTx` or `ARK_MNEMONIC`. Environment variables and config keys share a global namespace, so they take the full word: `ARKADE_MNEMONIC`.
- Use "Arkade" in a name only where it tells the thing apart, such as an Arkade wallet beside a Lightning wallet, or as part of "Arkade Script" or "Arkade asset". In code that deals only with Arkade, the word tells nothing apart, so name the thing instead: `OperatorInfo`, not `ArkadeInfo`.
- Give the everyday thing the bare word, and qualify the exception. In Arkade code, a bare `Address` is an Arkade address, and an onchain one takes the prefix: `onchainAddress`. Name an output type by what its shape requires: `VirtualOutput` when it must carry batch information, such as the batch expiry, `OnchainOutput` when only an onchain output fits, and a bare `Output` when either kind fits. Don't put "Vtxo" in a new name.
- Bitcoin words keep their Bitcoin meaning: `inputs` are transaction inputs, and a `witness` is a witness stack. Call what a function declares its `params`, and name a list for what it holds: `tapscripts`, not `leaves`.
- Name keys and services for whose they are: `operatorPubkey`, not `serverPubkey`, and `executorUrl`, not a delegatee name. A BIP322 object is a `Proof`, not an `Intent`.
- Renaming an exported symbol in a shipped SDK is a breaking change. Don't mass-rename a public API on your own: flag it and get confirmation first. Apply these rules freely to new code and non-exported identifiers.
