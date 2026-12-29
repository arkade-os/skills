# Arkade contract skills

Skills for an Arkade product: decide it, write the program, draw the coins, spend the contract, show one next action, and prove it on regtest.

Install them into a fresh project with the [skills CLI](https://skills.sh), then follow them in this order.

```bash
npx skills add arkade-os/skills
```

## What to do

1. **Product.** Follow `arkade-product`. A coin is not a balance. A `require` is not authorization. Pin the outputs in the address that gets funded. A standing order completes later without the funder. A token burn is the right, in place of `checkSig`.

2. **Write the program.** Follow `writing-arkade-programs`. It clones [arkade-os/compiler](https://github.com/arkade-os/compiler) and runs `arkadec`. Commit the `.ark` file and the artifact with the README from the next step. Leave `compiler/` untracked.

3. **covenant-viz.** Follow `covenant-viz`. Regenerate the README in that same commit: the coins, each program, each function as a signature and a short list, and one mermaid transaction per action. Inputs, the action, then outputs. A dotted edge is a same-index check the script writes. A `require` is not authorization. A direct send to an address is a second coin.

4. **Spend.** Follow `arkade-contract`. Mutinynet is the default session: `https://mutinynet.arkade.sh` and `https://mempool.mutinynet.arkade.sh/api`. The page subscribes. `ContractManager` writes. The screen reads the repository after `vtxo_received` and `vtxo_spent`. Leave `vendor/` untracked.

5. **Screen.** Follow `arkade-product-ui`. The screen follows the transaction that README draws for the current coin and shows one next action. It does not invent a second protocol.

6. **Regtest.** Follow `arkade-regtest`. It clones [ArkLabsHQ/arkade-regtest](https://github.com/ArkLabsHQ/arkade-regtest) and starts the stack:

   ```bash
   node regtest/regtest.mjs start --env .env.regtest --profile ark
   ```

   Inside that one end-to-end file, a direct send of sats must not count as the contract's position. Helpers go at the end of the file. Leave `regtest/` untracked.

7. **Nobody online.** Follow `arkade-executor` when a step must happen after the user closed the page: a renewal before the coin expires, a refund after a deadline, a deposit that becomes the coin it was for. An [executor](https://github.com/arkade-os/executor) sends the transaction a template describes, and the contract still decides whether it is allowed. A step that needs the owner's signature or a fresh value stays with the page.

8. **Swaps and Lightning.** Follow `arkade-intents` when the product pays or receives over Lightning, swaps BTC and Arkade assets, or pays Bitcoin addresses through a solver. Keep one `SwapClient` over durable storage, discover solvers from the network registry and Nostr, quote before funding instead of hardcoding a small `maxFee`, never set a fee ceiling on a cross-asset swap, and coordinate browser tabs with a Web Lock.
