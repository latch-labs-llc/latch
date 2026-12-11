# @latch-labs/cli

Command-line client for [Latch](https://github.com/latch-labs-llc/latch) —
split-control escrow on Solana.

> ⚠️ **Unaudited, experimental, devnet only. Do not use with real funds.**

```sh
npm install -g @latch-labs/cli
latch --help
```

Global options: `-u/--url <rpc>` (default devnet), `-k/--keypair <path>`
(default `~/.config/solana/id.json`).

## Full lifecycle

```sh
# Buyer creates the deal; the agreement file's SHA-256 goes on-chain.
latch create \
  --mint <MINT> \
  --party <BUYER> <SELLER> \
  --milestone 600000000 400000000 \
  --terms-file agreement.txt \
  --rule TimeoutRefund --timer FromDeadlock --timeout 604800 \
  --recovery <RECOVERY_AGENT> --recovery-delay 259200

latch sign <DEAL>                      # each party, with their own -k
latch deposit <DEAL> 1000000000 --from <BUYER_TOKEN_ACCOUNT>
latch ready <DEAL>                     # each party
latch approve <DEAL> 0                 # each approving party
latch release <DEAL> 0 --to <SELLER_TOKEN_ACCOUNT>   # anyone can crank

latch show <DEAL>                      # decoded on-chain state
latch events <DEAL>                    # full decoded event history
latch watch <DEAL>                     # follow the deal until it settles
```

## Watching a deal

`latch watch <DEAL>` polls the deal and prints one line each time its state
changes or a milestone is released. It exits on its own once the deal is
Completed or Cancelled.

```text
$ latch watch <DEAL> --interval 1
2026-12-11T21:53:32.281Z  Draft  paid out 0 / 1000000000 (0/2 milestones)
2026-12-11T21:53:40.311Z  Draft -> Signed  paid out 0 / 1000000000 (0/2 milestones)
2026-12-11T21:53:44.323Z  Signed -> Funded  paid out 0 / 1000000000 (0/2 milestones)
2026-12-11T21:53:52.346Z  Funded -> Active  paid out 0 / 1000000000 (0/2 milestones)
2026-12-11T21:54:03.376Z  Active  milestone 0 released  paid out 600000000 / 1000000000 (1/2 milestones)
2026-12-11T21:54:15.409Z  Active -> Completed  milestone 1 released  paid out 1000000000 / 1000000000 (2/2 milestones)
```

The first line is the deal as found. Times are when the watcher saw the
change (it polls every `--interval` seconds, default 10), not block times;
use `latch events` for the on-chain record. `--json` prints one JSON object
per line for piping into other tools:

```sh
latch watch <DEAL> --json | jq -r 'select(.state == "Active") | .deal'
```

`show`, `events` and `watch` only read, so they run without a keypair file.

Disputes and recovery:

```sh
latch dispute <DEAL>                   # raise a deadlock
latch withdraw-dispute <DEAL>          # raiser only; resumes the clock
latch settle-sign <DEAL> <AMOUNT_TO_PAYEE>   # all parties matching → resolvable
latch resolve <DEAL> --payer-ta <TA> --payee-ta <TA>
latch recovery-sign <DEAL> <AMOUNT_TO_PAYEE>  # recovery signers
latch recovery-exec <DEAL> --payer-ta <TA> --payee-ta <TA>  # after notice delay
latch cancel-draft <DEAL> / latch cancel-sign <DEAL> --payer-ta <TA>
```

Apache-2.0. Program ID (devnet): `BT8tr7YXYLQPsLMq3qCipY1fBKyjT3gmGQB5amV2v5yv`.
