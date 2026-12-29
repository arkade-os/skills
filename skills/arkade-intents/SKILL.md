---
name: arkade-intents
description: >
  Add Lightning payments, Arkade asset swaps, and Bitcoin address payouts with
  Arkade Intents (@arkade-os/swap). Use for createSwapClient, pay, receive,
  exchange, quote, accept, cancel, recover, openRfq, createSwapPaymentRouter,
  solver discovery over the registry and Nostr, BOLT11 and LNURL flows,
  BTC/USDT or token swaps, and offline executor claims. Do not use for
  authoring .ark programs or SDK batch proofs.
---

# Add Lightning and Arkade asset swaps

Arkade Intents (`@arkade-os/swap`) settles four routes through one `SwapClient` over a `Wallet`:

- `arkade -> lightning`: pay a BOLT11 invoice from an Arkade wallet.
- `lightning -> arkade`: mint a Lightning hold invoice and claim the sats into an Arkade wallet.
- `arkade <-> arkade`: swap BTC and an Arkade asset, or one Arkade asset for another, in one atomic Arkade transaction.
- `arkade -> onchain`: pay a Bitcoin address through a solver (`onchain -> arkade` is not served; board confirmed Bitcoin deposits with `Ramps` instead).

Every route follows one sequence: discover markets, verify a quote, persist the record and secrets before value moves, fund the contract the client derived itself, and drive the swap to a terminal outcome.

Do not confuse three unrelated surfaces that use the word "intent":

1. **Arkade Intents (`@arkade-os/swap`)**: quote-first swaps with solvers (this skill).
2. **Operator proofs (`Proof` in `@arkade-os/sdk`)**: BIP-322 messages that register inputs for a batch swap (`Intent` in `@arkade-os/sdk` is a deprecated alias for `Proof`).
3. **Wallet app links (`https://arkade.money/?action=connect|send`, `web+arkade://`)**: deep links that ask an external Arkade Wallet to return an address or send a BIP21 request.

## Install

Requires Node.js `22.13` or later.

```bash
pnpm add @arkade-os/sdk @arkade-os/swap
```

Use `@arkade-os/sdk` `0.5.25` or later and `@arkade-os/swap` `0.1.27` or later. Import from the v2 package root `@arkade-os/swap` (plus `@arkade-os/swap/node` or `@arkade-os/swap/repositories/*` for storage). Do not import deprecated v1 building blocks (`createOffer`, `RfqSwapManager`, `watchOfferSwaps`) from `@arkade-os/swap/protocol` in an application.

Add optional packages only when the flow uses them:

- `pnpm add eventsource` in Node.js, and call `configureEventSource((url) => new EventSource(url))` before `Wallet.create`.
- `pnpm add nostr-tools` when calling `generateSecretKey()` directly for `openRfq` (strict `pnpm` hides transitive dependencies).
- `pnpm add @arkade-os/solver-discovery` when previewing prices on keystrokes (`quoteOffer`), sizing a max send locally (`planOffer`), or listing markets with `discover` and `nostrCardTransport`.
- `pnpm add @arkade-os/lnurl-client` when paying external Lightning addresses (`name@domain`, `lnurl1…`) or claiming a Lightning address on `lnurl-server`.

## One client, durable storage, and browser tabs

`createSwapClient` is synchronous and opens no socket on construction, **but its background drive claims incoming Lightning payments and refunds expired lockups only while that client lives**. Never construct and dispose `createSwapClient` inside a component render or per-action `useEffect`. Keep one `SwapClient` instance for the life of the process or the driving browser tab, and `await client.ready` once at startup so interrupted swaps resume.

- **Restore order.** When importing an existing mnemonic, finish `await wallet.restore()` **before** calling `createSwapClient`. `client.ready` scans the wallet's transaction history once at startup to rebuild offer swap records; creating the client earlier misses everything `restore()` had not yet loaded.
- **No operator URL and no standalone emulator key.** `createSwapClient` reads the operator, network, and live `signerPubkey` from `wallet`. Leave `emulatorPubkey` unset: `unified-htlc-v1` (Lightning and Bitcoin routes) and `asset-swap-directed-nonce-v2` (negotiated asset swaps) sign with the operator's `signerPubkey`, and passing another `emulatorPubkey` makes `asset-swap-directed-nonce-v2` throw. Pass a 33-byte compressed hex `emulatorPubkey` only for a legacy feed-only `asset-swap-v2` solver (`solverd`) that still cosigns on a standalone emulator.
- **Keep virtual outputs renewed while offline.** Configure `executorProvider: new RestExecutorProvider(executorUrl)` on `Wallet.create` (or `executorUrl` on `ServiceWorkerWallet.setup`): `https://executor.mutinynet.arkade.sh` on mutinynet, `https://executor.arkade.sh` on mainnet, `http://localhost:7280` on regtest.
- **Storage is required.** There is no implicit fallback: calling `accept` without a repository throws `MissingCorridorDep("arkade", "repository")` so active swap secrets cannot be lost silently.

| Backend | Import from | Use for |
| --- | --- | --- |
| `IndexedDbAssetSwapRepository` | `@arkade-os/swap` | Browser apps |
| `SQLiteAssetSwapRepository` | `@arkade-os/swap/repositories/sqlite` | Node.js over `createNodeSqlExecutor(swapDatabasePath(network))` (`@arkade-os/swap/node`, one handle per file), or React Native SQLite |
| `RealmAssetSwapRepository` | `@arkade-os/swap/repositories/realm` | React Native Realm |
| `InMemoryAssetSwapRepository` | `@arkade-os/swap` | Tests only; nothing survives exit |

In `@arkade-os/swap` `0.1.27`, pass `new SQLiteAssetSwapRepository(createNodeSqlExecutor(swapDatabasePath(network)))` rather than `nodeSwapRepository(...)`: `@arkade-os/swap/node` compiles its own `.d.ts` bundle whose branded `AtomicDecimal` symbol does not unify with `createSwapClient` under `strict: true`. In a Node.js script that exits right after funding a send, pass `settlementConfig: false` to `Wallet.create` so background batch renewal is not writing to SQLite while shutdown closes the database. Long-lived services leave `settlementConfig` enabled.

### Browser multi-tab rule

Two browser tabs running `drive: "auto"` over one `IndexedDbAssetSwapRepository` race `pushClaim`, overwrite swap state and failure fields last-writer-wins, and can retire shared `ServiceWorkerWallet` contract rows while the other tab is still driving.

Run the active `SwapClient` inside a single `navigator.locks.request("arkade-swap-driver", ...)` holder. Other tabs either relay user actions (`quote`, `accept`, `receive`, `cancel`, `recover`) to the lock holder over `BroadcastChannel` and subscribe to its `onUpdate` broadcasts, or open a viewer with `policy: { drive: "readonly" }`. When forwarding errors across `BroadcastChannel`, serialize `{ name: err.name, message: err.message, reason: err.reason }` and branch on `err.name` rather than `instanceof`, because class bindings do not cross tabs.

### Mutinynet Node.js setup

Mutinynet is the default test session (`https://mutinynet.arkade.sh` and `https://executor.mutinynet.arkade.sh`):

```ts
import { configureEventSource, MnemonicIdentity, RestExecutorProvider, Wallet } from "@arkade-os/sdk";
import { SQLiteContractRepository, SQLiteWalletRepository } from "@arkade-os/sdk/repositories/sqlite";
import { completedSolverUsage, createSolverHealth, createSwapClient, type SwapClient } from "@arkade-os/swap";
import { createNodeSqlExecutor, swapDatabasePath } from "@arkade-os/swap/node";
import { SQLiteAssetSwapRepository } from "@arkade-os/swap/repositories/sqlite";
import { EventSource } from "eventsource";

configureEventSource((url) => new EventSource(url));

const EXECUTOR_URL = "https://executor.mutinynet.arkade.sh";
const walletDb = createNodeSqlExecutor("wallet-mutinynet.sqlite");
const swapDb = createNodeSqlExecutor(swapDatabasePath("mutinynet"));
const health = createSolverHealth();

const wallet = await Wallet.create({
    identity: MnemonicIdentity.fromMnemonic(process.env.ARKADE_MNEMONIC!, { isMainnet: false }),
    service: { operatorUrl: "https://mutinynet.arkade.sh" },
    executorProvider: new RestExecutorProvider(EXECUTOR_URL),
    // Short-lived scripts that exit after one send: settlementConfig: false
    storage: {
        walletRepository: new SQLiteWalletRepository(walletDb),
        contractRepository: new SQLiteContractRepository(walletDb),
    },
});

const client: SwapClient = createSwapClient({
    wallet,
    repository: new SQLiteAssetSwapRepository(swapDb),
    discovery: {
        nostr: { relays: ["wss://nostr.arkade.sh"] },
    },
    policy: {
        solverRouting: {
            health,
            failover: true,
            preferences: async ({ network, direction }) => ({
                mode: "usage",
                usage: completedSolverUsage(await client.swaps(), network, direction),
            }),
        },
    },
    corridors: {
        lightning: {
            executor: { provider: new RestExecutorProvider(EXECUTOR_URL) },
        },
        onchain: {
            executor: { provider: new RestExecutorProvider(EXECUTOR_URL) },
        },
    },
});
await client.ready;

// On shutdown (disposing the client does not close SQLite files):
// await client[Symbol.asyncDispose]();
// await wallet.dispose();
// await walletDb.close();
// await swapDb.close();
```

## Asset IDs, units, and discovery

Every route leg uses a CAIP-19 asset ID with the settlement rail as the namespace (`<rail>:<network>/<namespace>:<ref>`). The implemented rails are `arkade`, `bolt11`, and `bitcoin`. BTC uses `slip44:0` on `bitcoin` and `slip44:1` on `mutinynet`, `signet`, and `regtest` (`arkade:bitcoin/slip44:0` and `bolt11:bitcoin/slip44:0` are distinct assets).

Always build IDs with `btcOn` and `arkadeAsset`, never hand-written strings:

```ts
import { asset } from "@arkade-os/sdk";
import { Amount, arkadeAsset, btcOn, canonicalAssetId } from "@arkade-os/swap";

// Mutinynet USDT in the reference solver registry (decimals: 2)
const USDT_HEX = "f121ac9b7656797cc68d1e8fecacfbaa2069ec1461edf0bf2f3c37404cb9791a0000";

const BTC = btcOn("arkade", "mutinynet");
const USDT = arkadeAsset("mutinynet", asset.AssetId.fromString(USDT_HEX));

const resolved = canonicalAssetId("usdt", {
    network: "mutinynet",
    assets: [
        { ticker: "BTC", id: BTC },
        { ticker: "USDT", id: USDT },
    ],
});

// Convert human display strings at the UI boundary; keep bigint atomic units inside
const hundredDollars = Amount.parse("100.00", { decimals: 2 }); // 10000n
const label = Amount.format(hundredDollars, { decimals: 2 });    // "100"
```

Never assume token decimals: mutinynet's listed USDT (`f121ac9b…0000`) has `decimals: 2`, while mainnet assets often use `6` or `8`. Read `decimals` from verified asset metadata or the discovered `MarketLeg` (`market.base_asset.decimals` / `market.quote_asset.decimals`). Market card `name` and `ticker` fields are unverified solver labels; group and verify assets by canonical ID.

### Discovery

Follow the network registry and open Nostr discovery together. Do not copy a solver card into the application.

`createSwapClient` reads `REGISTRY_URL` for the wallet's network by default (`https://arkade-os.github.io/solver-registry/<network>.json`). A listed solver that advertises Nostr transports is then refreshed from its signed `kind 38859` card (`d` = the network). That refresh only updates solvers the registry already names.

Set `discovery.nostr.relays` so a solver that publishes a fresh signed card on those relays can serve a route before or without a registry listing:

```ts
const client = createSwapClient({
    wallet,
    repository,
    discovery: {
        nostr: {
            relays: ["wss://nostr.arkade.sh"],
            allowedPriceFeeds: [
                // exact price_feed URLs this product already trusts
                "https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd",
            ],
        },
    },
});
```

The client verifies each card's signature, author, network `d` tag, and age. A card older than two hours is dropped. Lightning and Bitcoin corridor markets need no price feed. A relay-discovered Arkade asset market is enabled only when its exact `price_feed` URL is in `allowedPriceFeeds`; omit that list on a Lightning-only client. Registry-listed asset markets stay available without it. Use the canonical asset ID from `await client.markets()` for a token that appears only on relays.

Read live fees and payout bounds from the discovered market. Call `await client.resolve(input)` when the UI needs to check whether the current snapshot serves a route before disclosing an invoice or amount over Nostr. If no market serves the route, `pay` and `receive` throw `UnsupportedRoute`.

Pass `discovery: { registryUrl }` to follow another registry, or `registryUrl: null` together with `discovery.nostr` for relay-only discovery. Pin a signed card with `discovery.localCards` only as a local override. **Never hand-edit a signed solver card.** `sig` is a BIP-340 Schnorr signature by `discovery_pubkey` over the canonical JSON of the entire card. Removing an entry from `markets[]` or editing a limit invalidates `sig`, and `validateCard` drops the card. Restrict routes or solvers with `policy.selectMarket`, `policy.allowedRegistries`, or `policy.solverRouting`. Do not pass `registryUrl: null` alongside `localCards` alone: `registryUrl: null` disables discovery unless `discovery.nostr` or `discovery.snapshot` is set.

### Open RFQ auctions

When comparing live bids across multiple solvers without pre-selecting one, broadcast an open RFQ (`kind 24860`). Only the pair and atomic size are published; no invoice, address, or wallet identity leaves the client. Pass a fresh conversation `secretKey` per search, and the same relays the discovered cards advertise:

```ts
import { generateSecretKey } from "nostr-tools";

const auction = await client.openRfq(
    { give: BTC, take: USDT, amount: 100_000n, amountOn: "give" },
    { secretKey: generateSecretKey(), relays: ["wss://nostr.arkade.sh"] },
);

const chosen = auction.bids[0];
if (!chosen) throw new Error("No solver bid arrived");

const quote = await client.quoteBid(auction, chosen); // binding terms; never fails over to another solver
const swap = await client.accept(quote);
```

`openRfq` waits for the collection window before it resolves. The default `windowMs` is `3000` (allowed range `1–30000`). Pass a shorter window for a fast preview, or a longer one when more bids should arrive. `onBids` reports each update while the auction is still open.

## Lightning swaps

### Pay a BOLT11 invoice (`arkade -> lightning`)

Lightning send is exact-out: the recipient gets `quote.take.amount` (the invoice amount), and your wallet locks `quote.give.amount` (`take + solver fee`) into a `unified-htlc-v1` contract that the solver can claim only by revealing the payment preimage. If the solver never pays, the drive reclaims the lockup automatically after `quote.refundLocktime` (`outcome: "refunded"`).

**Never hardcode a small constant ceiling like `maxFee: 500n`.** A proportional solver fee grows with the invoice: at `35 bps`, every invoice above `142,857` sats has a legitimate fee above `500` sats and fails with `MaxFeeExceeded`. Quote first so the user or policy checks the real fee, or size `maxFee` proportionally in basis points of the invoice:

```ts
import { btcOn } from "@arkade-os/swap";

// Preferred: quote, check proportional fee or confirm in UI, then accept
const quote = await client.quote({ to: bolt11 });
const ceilingSats = (quote.take.amount * 100n + 9_999n) / 10_000n + 100n; // e.g. 100 bps + 100 sats
if (quote.fee.amount > ceilingSats) {
    throw new Error(`Fee ${quote.fee.amount} sats exceeds ceiling ${ceilingSats} sats`);
}
const swap = await client.accept(quote);

// One-call alternative when the invoice amount is already known:
// const res = await client.pay(bolt11, {
//     maxFee: { amount: ceilingSats, asset: btcOn("arkade", "mutinynet") },
// });
// if (res.kind === "payment") console.log("Paid Arkade address directly:", res.txid);
```

- **Omit `amount` on amount-bearing invoices and BIP21 URIs.** Passing `amount` beside a destination that already encodes one throws `AmountMismatch`, even when both numbers match. Zero-amount BOLT11 invoices are refused (`AmbiguousDestination`).
- **Gate BOLT11 locally on both directions.** Supplying `corridors.lightning.decode` validates network prefix, absolute `expiresAt` (treating missing timestamps as expired), positive `amountSats`, and `paymentHash` on user send invoices before any Nostr request **and** on solver hold invoices before `receive` hands them to a payer.
- **`pay` handles Arkade addresses too.** Passing an `ark1…` / `tark1…` address runs a plain `wallet.send` at zero solver fee and returns `{ kind: "payment", txid }`; corridor swaps return `{ kind: "swap", swap }`.

### Receive over Lightning (`lightning -> arkade`)

Always call `client.receive`, which persists the swap and its claim preimage (and registers any offline executor delegation) **before** returning the solver's hold invoice:

```ts
const request = await client.receive({ via: "lightning", amount: 25_000n }); // exact sats credited to wallet
console.log(request.artifact.bolt11);       // show QR to payer; asks payer for request.give.amount
console.log(request.offlineClaim);          // "executor" when delegated, undefined when online-only

const stop = client.onUpdate(({ swap, outcome }) => {
    if (swap.id !== request.id) return;
    if (outcome === "claimed" || outcome === "lapsed") stop();
});
```

- **Never display `quote.artifact.bolt11` before `accept(quote)` resolves.** An invoice from `quote` alone has no stored claim secret; if the process restarts after the payer pays, the lockup cannot be claimed.
- **Offline claims.** When `corridors.lightning.executor` is set (Executor `v0.0.9` or later with `UNIFIED_CLAIM_TEMPLATE_ID` active) and `request.offlineClaim === "executor"`, the executor claims the Arkade lockup if the app is closed. When `request.offlineClaim` is `undefined`, keep the client running until `outcome === "claimed"`, or the swap ends `lapsed` (never `refunded`, because none of your wallet's funds were locked). The executor can decrypt the sealed preimage once delegated, so point only at an executor you trust not to collude with the solver.

### Sizing a max ("drain") Lightning send without binary search

On `arkade -> lightning` (and `arkade -> onchain`), the invoice is `take` and the lockup is `give = take + fee`. Requesting an invoice for `wallet.getBalance().available` asks the wallet to fund `available + fee` and throws `InsufficientFunds`.

Do not binary-search live LNURL callbacks and Nostr RFQs. Compute the exact maximum receivable satoshis locally from the discovered market with `planOffer` from `@arkade-os/solver-discovery` (`safetyBps: 0` matches `intent-solver`'s `giveSatsFor` / `payoutSatsFor` rounding), then request a single invoice:

```ts
import { assetIdOf, discover, nostrCardTransport, planOffer, sideLimits } from "@arkade-os/solver-discovery";

const { available } = await wallet.getBalance();
const { markets } = await discover({
    network: "mutinynet",
    cardTransports: [nostrCardTransport({ relays: ["wss://nostr.arkade.sh"] })],
});
const lnMarket = markets.find(
    (m) => assetIdOf(m.base_asset)?.startsWith("arkade:") && assetIdOf(m.quote_asset)?.startsWith("bolt11:"),
);
if (!lnMarket) throw new Error("No Lightning market available");

const plan = planOffer({
    market: lnMarket,
    give: "base",
    giveAmount: BigInt(available),
    safetyBps: 0,
});
const bounds = sideLimits(lnMarket, "quote");
const maxSendableSats =
    bounds && plan.receive.atomic > bounds.max ? bounds.max : plan.receive.atomic;
```

### LNURL and Lightning addresses (in and out)

- **LNURL-in (answering a LUD-06 callback):** A payer's wallet sends `amount` in millisatoshis and rejects any invoice whose BOLT11 amount differs. `receive()` adds the solver fee on top of `amount`, so use `quote` with `amountOn: "give"` (pinning what the payer sends; your Arkade wallet receives `quote.take.amount` after the fee) and call `accept(quote)` **before** returning `{ pr }`:

  ```ts
  const msats = BigInt(callbackAmountParam);
  if (msats <= 0n || msats % 1_000n !== 0n) throw new Error("Amount must be whole satoshis");

  const quote = await client.quote({ via: "lightning", amount: msats / 1_000n, amountOn: "give" });
  const accepted = await client.accept(quote);
  if (accepted.artifact?.kind !== "invoice") throw new Error("Expected a BOLT11 invoice");
  return { pr: accepted.artifact.bolt11 };
  ```

  For persistent `name@domain` addresses and server-claimed offline receives without running your own callback endpoint, use `arkadeLnurl` from `@arkade-os/lnurl-client/arkade` against [ArkLabsHQ/lnurl-server](https://github.com/ArkLabsHQ/lnurl-server).

- **LNURL-out (paying `alice@example.com` or `lnurl1…`):** `SwapClient` does not resolve LNURL strings directly (`UnsupportedRoute`). Resolve the LUD-06/LUD-16 target with `@arkade-os/lnurl-client`, pay the returned BOLT11 with `SwapClient`, and verify settlement with `{ expect: inv }`:

  ```ts
  import { createLnurlClient } from "@arkade-os/lnurl-client";

  const payer = createLnurlClient();
  const payReq = await payer.resolve("alice@example.com");
  const inv = await payer.requestInvoice(payReq, { amountSat: 5_000 });
  if (inv.kind !== "bolt11") throw new Error("Expected a BOLT11 invoice");

  const quote = await client.quote({ to: inv.pr });
  await client.accept(quote);

  if (inv.verify) {
      const status = await payer.pollVerify(inv.verify, { timeoutMs: 120_000, expect: inv });
      console.log("Settled:", status.settled);
  }
  ```

  To handle Arkade addresses, BOLT11, Bitcoin addresses, and LNURL through one router, pass each rail from `lnurlRails({ client: payer, arkade: arkRail(), lightning: lightningRail(client) })` (`@arkade-os/lnurl-client/arkade`) to `router.use(rail)` on the `PaymentRouter` returned by `createSwapPaymentRouter`.

## Arkade asset swaps (`arkade <-> arkade`)

Asset swaps exchange BTC for an Arkade asset, an Arkade asset for BTC, or two Arkade assets within one atomic Arkade transaction. The winning solver card selects how `quote` prices the trade:

- **Negotiated RFQ (`asset-swap-directed-nonce-v2`):** When the card carries `discovery_pubkey` and `transports.nostr.relays` (such as `ln-solver-mutinynet`), `quote` requests a signed quote over Nostr, checks it against the card's price feed, and derives a directed swap contract that only that quoting solver can fill (`fulfill`), while you alone can `cancel` without the solver's signature.
- **Feed-priced offer (`asset-swap-v2`):** When the card carries `price_feed` and no relay (such as `frenchman` on mutinynet or `solverd` on regtest), `quote` prices locally from the cached feed (`30s` TTL, `safetyBps: 0`) and `accept` funds a standing swap contract with an `0x03` offer extension packet that any solver can fill while your app is offline.

```ts
import { asset } from "@arkade-os/sdk";
import { arkadeAsset, btcOn } from "@arkade-os/swap";

const BTC = btcOn("arkade", "mutinynet");
const USDT = arkadeAsset(
    "mutinynet",
    asset.AssetId.fromString("f121ac9b7656797cc68d1e8fecacfbaa2069ec1461edf0bf2f3c37404cb9791a0000"),
);

// 1. Quote and verify the payout amount before funding
const quote = await client.quote({
    give: BTC,
    take: USDT,
    amount: 100_000n, // sats given (or set amountOn: "take" with asset base units when buying)
    amountOn: "give",
});
console.log({
    giveSats: quote.give.amount,
    takeUnits: quote.take.amount,
    feeInTakeUnits: quote.fee.amount,
    expiresAt: quote.expiresAt,
});

// 2. Fund after user approval (marks contract genericallySpendable: false)
const swap = await client.accept(quote);

// 3. Watch for "filled", or let the user cancel an unfilled deposit
client.onUpdate(({ swap: current, outcome }) => {
    if (current.id === swap.id) console.log("Asset swap outcome:", outcome);
});
```

### Rules that prevent broken asset swaps

1. **Never pass `maxFee` or `policy.maxFee` on cross-asset swaps.** On a swap between two different assets, `quote.fee` is denominated in `take` units measured against the solver's own price feed, so a fee ceiling cannot prove fair execution. Passing `maxFee` to `client.exchange(...)` — or calling `client.exchange(...)` on a client configured with `policy.maxFee` — throws a plain `Error` before funding. Always use `client.quote(...)` -> check `quote.take.amount` against a price you trust (or user confirmation) before `quote.expiresAt` -> `client.accept(quote)`.
2. **Do not fire `client.quote` on every keystroke (`quote_conflict`).** An open negotiated quote holds solver inventory for ~30 seconds (`quote.expiresAt`, Unix seconds). Requesting a second quote from the same wallet while the first is still open can throw `SwapRefusal` (`reason: "quote_conflict"`). Use `quoteOffer` from `@arkade-os/solver-discovery` for debounced input previews, call `client.quote` once when the user opens confirmation, and wait until `quote.expiresAt` if they back out without funding.
3. **Bounds apply to `take` (what the solver pays out).** A card's `min_*_amount` / `max_*_amount` bound the side the solver delivers. Both `min_*_amount: "0"` and `max_*_amount: "0"` disable paying out that side; an enabled side needs `1 ≤ min ≤ max`. Buying an asset with BTC supports `amountOn: "give"` or `"take"`; selling an asset for BTC on an RFQ relay card supports `amountOn: "give"`. Keep `policy: { solverRouting: {} }` enabled so feed-only `amountOn: "give"` quotes also throw `SwapRefusal("amount_out_of_range")` before funding rather than locking an unfillable offer.
4. **330-sat carrier and whole-balance swaps.**
   - **Buying an asset with BTC:** the spread comes out of `take`, so `amount: BigInt(available), amountOn: "give"` swaps the entire BTC balance, unless the market sets `charges_delivered_carrier: true` (which deducts the 330-sat carrier delivered under the asset from the deposit).
   - **Selling an asset for BTC:** every Arkade asset sits on a 330-sat Taproot carrier (`quote.depositCarrierSats`). Pass only the asset's integer base units in `amount` — never add 330 to `amount`. `accept()` attaches the carrier automatically. On an RFQ card where the solver keeps the carrier, `quote.fee.amount` includes those 330 sats; on a feed-only card, the payout returns them.
   - **Direct recipient payout:** to deliver swapped assets directly to another Arkade address on the same operator, pass `assetPayment: { receiveAddress }` in `QuoteInput`.
5. **Cancellation, batch expiry, and fill races.** `accept` registers the swap contract on the wallet's `ContractManager` with `genericallySpendable: false`, so `wallet.send`, `settle`, and renewal never spend an open offer. Because the swap contract has no script fill deadline, keep a cancel button wired to `await client.cancel(swap.id)` whenever `outcome === "open"` (an unfilled virtual output left past its batch expiry is swept by the operator and transitions to `needs_recovery`). `cancel` races a fill safely: if the solver already spent the deposit through `fulfill`, `cancel` classifies the spending path (never classify by balance delta, because cancelling an asset offer returns the asset and looks identical by unit count) and resolves `{ outcome: "filled" }` without throwing.

## Bitcoin address payouts and `createSwapPaymentRouter`

When building a unified send flow that accepts an Arkade address, a BOLT11 invoice, a Bitcoin address, or a BIP21 URI in one input, wire `createSwapPaymentRouter`:

```ts
import { createSwapPaymentRouter } from "@arkade-os/swap";

const router = createSwapPaymentRouter(wallet, client, {
    claimFeeRateSatVb: 6, // floor for the onchain HTLC claim budget (live estimate + 50% wins when higher)
});

const routeQuote = await router.route({ raw: destination, amount: 25_000 }); // omit amount on amountful BOLT11/BIP21
const handle = await routeQuote.send();
handle.subscribe((update) => {
    if (update.status === "sent" || update.status === "settled") {
        console.log(update.result?.railId, update.result?.txid, update.result?.swapId);
    }
});
```

`SWAP_ROUTER_PRIORITY` ranks `["ark", "lightning", "onchain-swap", "collab-exit", "onchain"]`. Unified Bitcoin HTLC withdrawals (`onchain-swap`) require a Taproot (`bc1p…` / `tb1p…` / `bcrt1p…`) destination; when the destination is non-Taproot, outside the discovered market's payout bounds, or no solver is reachable, `onchain-swap` drops out at `available()` and the router falls back cleanly to `collab-exit` (via the wallet's executor) or `onchain` (`Ramps` batch offboard).

On `arkade -> onchain` solver swaps, `maxFee` must cover **both** the solver's fee (`fee_bps` + `fee_flat` from the discovered market) and the onchain claim miner fee budget. Keep the client open until `outcome === "claimed"`, or configure `corridors.onchain.executor` (which delegates quotes requiring 1 confirmation). Never set `corridors.onchain.claimFeeRateSatVb: null` unless you also supply `corridors.onchain.claim` and `policy.rfq.onchainHtlcMaxNetworkFeeSat`.

## Outcomes, errors, and sweep recovery

Every error thrown by `resolve`, `quote`, `accept`, `pay`, `receive`, or `exchange` happens **before** value moves. Once funded, progress and problems arrive through `client.onUpdate` and `client.swaps()`:

| Route | Terminal success | Uncompleted outcome | Meaning of uncompleted outcome |
| --- | --- | --- | --- |
| `arkade <-> arkade` | `filled` | `cancelled` | You cancelled the unfilled deposit and got it back |
| `arkade -> lightning` | `paid` | `refunded` | Solver did not pay; lockup refunded after `refundLocktime` |
| `arkade -> onchain` | `claimed` | `refunded` | Solver did not fill; lockup refunded after `refundLocktime` |
| `lightning -> arkade` | `claimed` | `lapsed` | Payer never paid or claim window closed; nothing left your wallet |

Narrow pre-funding errors cleanly:

- `isSwapError(err)` matches the 16 closed `SwapError` classes (`UnsupportedRoute`, `SwapRefusal`, `AmbiguousDestination`, `AmountMismatch`, `MaxFeeExceeded`, `InsufficientFunds`, `QuoteExpired`, `QuoteVerificationFailed`, `AcceptConflict`, `NotCancellable`, `ClientDisposed`, `MissingCorridorDep`, `DiscoverySnapshotUnavailable`, `InconsistentRoute`, `AmountEncodingUnsupported`, `OperatorUnreachable`).
- Solver transport failures during `quote()` throw `SolverUnavailable`, `SolverResponseInvalid`, or `SolverRoutesUnavailable` — narrow them with `instanceof`.
- `needs_recovery` is never terminal and never retried silently: either the swap is **blocked** (`swap.blockedReason` explains what is waiting, and `recover` throws `SwapDriveRefusedError` with `reason: "nothing-swept"` or `"refund-window-open"`), or its virtual output expired with its batch and was **swept** (`recover` settles it back into the wallet):

```ts
import { isSwapError, SwapDriveRefusedError } from "@arkade-os/swap";

client.onUpdate(async ({ swap, outcome }) => {
    if (outcome !== "needs_recovery") return;
    try {
        await client.recover(swap.id);
    } catch (err) {
        if (err instanceof SwapDriveRefusedError) {
            console.warn(swap.id, err.reason, swap.blockedReason ?? err.message);
            return;
        }
        if (isSwapError(err)) {
            console.error(swap.id, err.name, err.message);
            return;
        }
        throw err;
    }
});
```

## Prove it on regtest

Extend the single end-to-end test from `arkade-regtest`; do not write unit tests that mock quotes or PSBTs.

`arkade-regtest`'s default locktimes are block-denominated (`< 512`). `unified-htlc-v1` requires seconds-denominated delays (`>= 512`, or `unilateralClaimDelay` refuses before quoting), and `solverd`'s inventory expires in seconds under block-typed defaults. Put all five operator delays in seconds mode (`>= 512`, with `ARKD_VTXO_TREE_EXPIRY >= 6000`) and disable background mining:

```bash
cat > .env.regtest <<'ENV'
AUTOMINE_INTERVAL=0
ARKD_IMAGE=ghcr.io/arkade-os/arkd:v0.9.29
ARKD_WALLET_IMAGE=ghcr.io/arkade-os/arkd-wallet:v0.9.29
ARKD_SIGNER_IMAGE=ghcr.io/arkade-os/arkd-signer:v0.9.29
EMULATOR_IMAGE=ghcr.io/arkade-os/emulator:v0.0.9
EXECUTOR_IMAGE=ghcr.io/arkade-os/executor:v0.0.9
ARKD_VTXO_TREE_EXPIRY=7200
ARKD_BOARDING_EXIT_DELAY=4096
ARKD_UNILATERAL_EXIT_DELAY=2048
ARKD_PUBLIC_UNILATERAL_EXIT_DELAY=2048
ARKD_CHECKPOINT_EXIT_DELAY=2048
ENV
```

Pick the profile matching the route under test (do not run `solver` and `intent-solver` together on one stack unless funded separately, as both draw from the regtest operator wallet):

- **Feed-priced Arkade asset swaps (`solver` profile):**
  ```bash
  INTENT_SOLVER_IMAGE= node regtest/regtest.mjs start --env .env.regtest --profile solver
  ```
  `solver-init` funds `solverd` (`http://localhost:7091`), mints a fresh regtest asset on every clean boot (discover its ID from the solver rather than hardcoding it), and serves a mock price feed on `http://localhost:8088`. `solverd` fills `asset-swap-v2` offers cosigned with `REGTEST_EMULATOR_PUBKEY` from `@arkade-os/sdk`.
- **Lightning, Bitcoin onchain, and offline executor claims (`intent-solver` + `executor` profiles):**
  ```bash
  node regtest/regtest.mjs start --env .env.regtest --profile intent-solver --profile executor
  ```
  Brings up `intent-solver` (`http://localhost:8787/healthz`), two LND nodes (`lnd` and `lnd-peer`) with a balanced channel, `strfry` (`ws://localhost:7777`), and the executor (`http://localhost:7280`, admin `http://localhost:7281`). Create counterparty BOLT11 invoices with `node regtest/regtest.mjs create-invoice --secondary` and pay hold invoices from `lnd-peer` with `docker exec lnd-peer lncli --network=regtest payinvoice --force <bolt11>`. When testing offline claims before the executor image preloads the claim template, register `unified-htlc.json` and `unified_claim.json` (`UNIFIED_CLAIM_TEMPLATE_ID`) on `http://localhost:7281` first, dispose the client after `receive()`, pay the hold invoice from `lnd-peer`, and assert the wallet's spendable balance reaches `request.take.amount` with no client running.
