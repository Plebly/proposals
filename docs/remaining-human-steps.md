# Remaining human steps — signet, then mainnet

**Date:** 2026-09-13  
**Audience:** ops / keyholders / whoever will run live money-path tests  
**Code status:** High + soft-launch product gaps that can be fixed in code are shipped (Workers + SPA on `main`). Bounty structured PSBT path is unit-tested; **A2b signet rehearsal has not been run**. Live deploy is still **signet**. The signet Worker now runs `escrow_mode: multisig` (secrets `ESCROW_DESCRIPTOR` + `ESCROW_ADDRESS_MAP`; `TEST_ESCROW_ADDRESS` removed for the 2-of-3 rehearsal). Mainnet is a separate Worker (`plebly-api-production`) until cutover. The [PR #7](https://github.com/Plebly/proposals/pull/7) protocol pack is on proposals `main`. This doc is **only** what humans still must do.

Related: [`bounty-psbt.md`](bounty-psbt.md) (how bounty money moves now), [`system-as-implemented.md`](system-as-implemented.md), [`post-mvp-roadmap.md`](post-mvp-roadmap.md), [`mainnet-launch-ops.md`](mainnet-launch-ops.md), [`TESTING.md`](../proposals/TESTING.md), [`KEYHOLDERS.md`](../proposals/KEYHOLDERS.md), [`REVIEWERS.md`](../proposals/REVIEWERS.md).

### After MVP

Launch blockers stay in this checklist. Product expansion beyond governance is in [`post-mvp-roadmap.md`](post-mvp-roadmap.md). **Parameter votes** stay deferred until eligibility / quorum / activation rules are published in `PARAMETERS.md`.

---

## What code already does (do not redo)

- Workers API + SPA on **signet** (mempool signet, GitHub App/OAuth)
- Escrow hard mode boundary (`single-key-test` | `multisig` | refuse)
- Live `TEST_*` addresses point at **operator Sparrow signet receives** (listed demos updated; [PR #6](https://github.com/Plebly/proposals/pull/6) on `main`)
- Reviewer bootstrap / earn / funder removal / decision quorum
- Ops roles: nominate / vote / tally (volume-gated; no custody)
- Claim extension request UI + **one-shot** +30d on approve (no stacking; `409` if reused)
- Funding-window `extend` ballot → **one-shot** +90d (`fundext:`)
- Listing challenge UI (eligible funder → reviewer ballot → decline PR)
- SPA `/declined` archive + funder contributor badges (when amount is public)
- Platform fee: `completed` outcome returns `platform_fee` advisory (3% platform + 2% keyholders) for keyholders
- `POST /claims/outcome` `completed` binds to tallied `deliverable_confirm` / `second_review` via `decision_id` (or audited `force:true` + `force_note`; mainnet also needs `ALLOW_FORCE_OUTCOME=true`)
- Cron auto-tallies expired review / removal / ops-role ballots
- Flip tooling: `workers/scripts/flip-to-mainnet.sh`, smoke scripts
- Bounty structured PSBT (Type 1 / Type 2): schema freeze at allocate, structure when pot is full, four-branch constructor, challenge select, hash-gated KH sign, combine **without** broadcast, dual-ack settle. Direct drip is unchanged. Writeup: [`bounty-psbt.md`](bounty-psbt.md).

**Already on proposals `main` ([PR #7](https://github.com/Plebly/proposals/pull/7) and follow-ups):**

- `docs/governance/reviewer-removals.md` seed (removal evidence/result PRs write here)
- `SEQUENCE.md` + `scripts/assign-sequence.mjs`
- Allocate-on-merge workflow/script (still needs `secrets.PLEBLY_HOOK_SECRET` if unset — see A4)
- Signet fee-txid allowlist for seed demos

Live check:

```bash
curl -sS https://api.plebly.fund/health | jq '{ok,network,escrow_mode,escrow_ready,escrow_descriptor_set,escrow_test_address_set,signet_test_escrow,lightning_enabled,fee_address_mode}'
# expect today: ok=true, network=signet, escrow_mode=multisig, escrow_ready=true,
#               escrow_descriptor_set=true, escrow_test_address_set=false,
#               signet_test_escrow=false, lightning_enabled=true (creator Lightning
#               Address gifts; lightning_swap_enabled=false, the OpenNode/Boltz rail),
#               fee_address_mode=shared until A1b
# ai_review, x_oauth, mainnet_secrets_present moved to /health?ops=1 (hook secret).
curl -sS https://api.plebly.fund/reviewers | jq .count
# expect: 0 until you bootstrap
```

---

## Part A — Full signet testing (human)

Deployed mode is **`escrow_mode: multisig`** (signet 2-of-3 rehearsal). Allocate hands each proposal the next address from `ESCROW_ADDRESS_MAP` (atomic; it never falls back to a shared address and returns `501 pending_address_map` when the map runs out). Workers hold no spend keys. `TEST_ESCROW_ADDRESS` (`tb1qhj27cegpek02g8g4peps0x7gqs0svvs888svyz`, the `PLEBLY-SIGNET-DEMO` row in `ESCROW_INDEX.md`) is no longer configured on the Worker.

Listings created before the cutover keep the `escrow_address` in their proposal file. The listed `PLEBLY-KNOTS-SIZE-VALUE-SPAM` escrow (`tb1qf8ag…`, `ESCROW_INDEX.md` index 1) is a single-key Sparrow receive (P2WPKH), not a 2-of-3 map address.

Earlier this section described `single-key-test`, where every proposal shared `TEST_ESCROW_ADDRESS` and `POST /claims/outcome` `completed` could not authorize disbursement. That limit belonged to single-key-test; confirm the disbursement paths in A2b before relying on them.

### A1. Wallet you control (required for any spend)

Listed demos and Worker `TEST_*` already use **your** Sparrow signet receives (smoke + Knots). Fee is a dedicated receive (`tb1qehu65…`) in git; confirm the live Worker + CI var after deploy.

1. Sparrow → Network → **Signet** → wallet that owns the live receives (keys stay local).
2. Optional: create a **dedicated** fee/bond receive (recommended before serious rehearsal accounting).
3. The Worker is in multisig mode. **Do not** set `TEST_ESCROW_ADDRESS` while `ESCROW_DESCRIPTOR` / `ESCROW_ADDRESS_MAP` are set: the Worker refuses that combination and reports `escrow_mode=misconfigured`. To change the fee receive, set only `TEST_SUBMISSION_FEE_ADDRESS` (prefer ≠ any escrow). To change escrow addresses, update `ESCROW_ADDRESS_MAP` (Part B).
4. After any deploy, confirm mode:
   ```bash
   curl -sS https://api.plebly.fund/health | jq .
   # expect escrow_mode=multisig, escrow_ready=true, lightning_enabled=true (gift rail),
   #        escrow_config_error=null, escrow_descriptor_set=true, escrow_test_address_set=false
   ```
5. Keep listed demo `escrow_address` fields aligned with Sparrow (already done for smoke + Knots).
6. Faucet fund fee + escrow addresses as needed.

### A1b. Unique fee/bond receives (assignment is the toggle)

No `FEE_UNIQUE` flag. Unique mode turns **on the moment** watch-only receive material is assigned. Until then, every session is issued the shared `tb1qehu65…` and a chain watcher can still reuse that txid.

Do this **before** a new 10k fee/bond. If a shared-address payment is already sitting unused, submit that listing first — unique mode will not accept it.

1. In **plebly-sparrow** (Signet), export the **account** xpub/tpub. Never an xprv. Raise the gap so new receive indexes are visible.
2. Assign it (secret, no redeploy required for secrets):
   ```bash
   cd workers
   npx wrangler secret put FEE_RECEIVE_XPUB
   # paste tpub/xpub
   ```
   Or, instead of an xpub, paste unused receives as a map (var or secret) and redeploy:
   `FEE_ADDRESS_MAP='{"0":"tb1…","1":"tb1…"}'`
3. Confirm the toggle flipped:
   ```bash
   curl -sS https://api.plebly.fund/health | jq .fee_address_mode
   # expect: "unique"
   ```
4. After this, pay **only** the address shown while signed in. New payments to the published shared address do not count.

### A2. Money-path rehearsal (opt-in spend)

| Step | What you do | Notes |
|------|-------------|--------|
| Submission fee | Sign in → last step issues **your** address → exact **10,000** sats | Shared `tb1qehu65…` only before A1b. After A1b, pay the issued address |
| Submit / amend | Log in on plebly.fund | GitHub session |
| Allocate | Hook `POST /escrow/allocate` (or allocate-on-merge once `PLEBLY_HOOK_SECRET` is set) | Response must show `escrow_mode: "multisig"` and a per-proposal address from the map |
| Donate | Send signet sats to escrow | mempool.space/signet |
| Claim floor | Fund escrow to **≥ 100,000** sats confirmed | Or temporarily lower floor on a test branch only |
| Claim bond | Exact **10,000** sats to the issued bond address | Same A1b toggle as the listing fee |
| Deliverable + review | Submit deliverable; vote ballots | Needs reviewers (A3) |
| Extension (optional) | Fulfiller → **Request 30-day extension** on project | One-shot; reviewers approve; confirm `claim_window_ends_at` |
| Listing challenge (optional) | Eligible funder on listed/funding/claimable | Opens reviewer ballot; on pass → decline PR → `/declined` |
| Removal (optional) | Eligible funder on `/reviewers` | Evidence + result PRs write to `docs/governance/reviewer-removals.md` |
| **Completed / release** | Hook with `decision_id` of tallied approve | **Blocked** until multisig: `outcome: completed` → 403 |

Read-only anytime: `cd workers && npm run smoke:signet`.

Completed outcome shape (once multisig):

```bash
curl -sS -X POST "$API/claims/outcome" \
  -H "X-Plebly-Hook-Secret: $HOOK_SECRET" \
  -H "content-type: application/json" \
  -d '{"proposal_id":"…","outcome":"completed","decision_id":"…-deliverable_confirm-r1-…"}'
```

Response includes `platform_fee` advisory (`platform_fee_sats`, `fulfiller_sats`, ops address). Keyholders include the 3% platform output at disbursement — Worker never moves funds.

`force: true` requires `force_note` (≥8 chars) and writes `forceoutcome:*` audit rows. On mainnet it also needs Worker var `ALLOW_FORCE_OUTCOME=true`. Avoid on real money.

### A2b. Bounty structured PSBT (signet)

Bounty only. Direct stays on the monthly drip / A2 table above. Worker constructs unsigned PSBTs. A keyholder Broadcast click is the only send. This table is a **mainnet flip gate**. How the path works: [`bounty-psbt.md`](bounty-psbt.md).

| Step | What you do | Notes |
|------|-------------|--------|
| Freeze | Allocate a bounty (no milestones = Type 1) | Locks `psbt_kind`, allocations, reserve % |
| Fund | Confirmed donate UTXOs ≥ allocations + reserve + miner fee | `GET /proposals/:id/structured-funding` |
| Structure | Keyholders → Signing: Ledger or SeedSigner, then Broadcast | Settlement waits for one confirmation, then the Worker records structured funding. Hook `POST /proposals/:id/structured-funding/confirm` remains if the tx was already broadcast outside the Worker |
| Refund path | Available immediately after confirm | `refund` / `timelock` / `reserve_refund` — no award required |
| Award | Bonded builder with an **on-chain** payout | Adds `clean` + `disputed` |
| Challenge | Proposer marks done; donors flag or wait | Selects `disputed` or `clean` |
| Sign | Keyholders → Signing: Ledger or SeedSigner on the published PSBTs | Each confirmation is stored. No PSBT file paste |
| Broadcast | Click Broadcast after the signature threshold | Worker sends once. Mainnet waits for one confirmation before settlement. No second keyholder pastes a txid |
| Settle | Same Broadcast click, after the transaction is seen | Hook `POST /proposals/:id/branches/:alloc/confirm` remains for a tx already broadcast outside the Worker |
| Reserve | After every work output settles | Worker selects `reserve_refund` |

Live check: `GET /proposals/:id/branches` shows `selected` + `signoff`. `GET /keyholders/branch-queue` is keyholder-only.

### A3. Reviewer quorum (required for review e2e) — YOU

Live roster is empty until you seed (`GET /reviewers` → `count: 0`). Seats are **permanent**.

1. Choose **exactly five** final user ids (`github:{login}`, `x:{id}`, or `nostr:{pubkey}`).
2. Seed:
   ```bash
   cd proposals
   export HOOK_SECRET='…'   # never commit
   export API='https://api.plebly.fund'
   ./scripts/bootstrap-reviewers.sh \
     'github:…' 'github:…' 'github:…' 'github:…' 'github:…'
   ```
3. Mirror into `REVIEWERS.md` via PR (fill the bootstrap table).
4. Confirm `GET /reviewers` → `count: 5`.

Optional ops seats (coordination labels only):

```bash
curl -sS -X POST "$API/ops/roles/bootstrap" \
  -H "X-Plebly-Hook-Secret: $HOOK_SECRET" \
  -H "content-type: application/json" \
  -d '{"user_ids":["github:…","github:…"]}'
```

Role **votes** stay gated until ≥10 platform completions and ≥5 active reviewers.

### A4. Optional signet completeness

| Item | Why | How |
|------|-----|-----|
| Dedicated signet fee receive | Split from smoke escrow (in git as `tb1qehu65…`) | Confirm live Worker `TEST_SUBMISSION_FEE_ADDRESS` + CI `vars.SUBMISSION_FEE_ADDRESS` |
| Unique fee/bond receives (A1b) | Stops txid front-run on the public address | `FEE_RECEIVE_XPUB` or `FEE_ADDRESS_MAP` — `/health` `fee_address_mode=unique` |
| Allocate-on-merge secrets | Auto escrow after list merge | `vars.PLEBLY_API_URL` set; still need `secrets.PLEBLY_HOOK_SECRET` (= Worker `HOOK_SECRET`) on Plebly/proposals |
| `BTCDECODED_MCP_KEY` | Deliverable AI Reviewer (Intelligence MCP); else `unavailable` | `npx wrangler secret put BTCDECODED_MCP_KEY` (developer-tier `bdi_` key, not Intelligence `INTERNAL_MCP_KEY`) |
| `ANTHROPIC_API_KEY` | Listing draft-assist (`POST /ai`); not the deliverable path | `npx wrangler secret put ANTHROPIC_API_KEY` |
| X OAuth | X login | `X_CLIENT_ID` / `X_CLIENT_SECRET` |
| Nostr event fanout | Optional ops broadcast | `NOSTR_OPS_NSEC` Worker secret |
| Replace seed zero fee txids | Before mainnet | Real 10k payments on demo listings (CI allowlist is signet-only) |
| GitHub bridge App (cross-repo) | Other projects label → Plebly draft | Worker secret + `vars.PLEBLY_BRIDGE_WEBHOOK=1` + labels on proposals are done. Still: point App webhook URL/secret at Worker (secret in `/tmp/plebly-github-webhook-secret.txt` until pasted), publish/optional install, install on a test repo — see [`github-bridge.md`](github-bridge.md) |

### A5. Optional: signet multisig rehearsal (separate from default deploy)

Default signet is **not** a 3-of-5 dress rehearsal. To rehearse multisig **before** mainnet:

1. Build a **signet** 3-of-5 (or test multisig) in Sparrow; derive an address map.
2. **Remove** `TEST_ESCROW_ADDRESS` from Worker vars.
3. Set secrets `ESCROW_DESCRIPTOR` + `ESCROW_ADDRESS_MAP`.
4. Redeploy; `/health` must show `escrow_mode=multisig`, `escrow_map_remaining > 0`, `escrow_test_address_set=false`.
5. Allocate (per-index addresses), then `outcome: completed` with `decision_id` is allowed by the Worker gate.
6. Actual cosign / broadcast of the release tx remains a human Sparrow operation.

Gifts on the default signet deploy go to the builder's Lightning Address in real bitcoin while `SIGNET_ONLY` is off (`/parameters` `lightning_payments_enabled=true`). The OpenNode/Boltz rail still needs `BITCOIN_NETWORK=testnet` (or mainnet) and stays off on signet.

### OpenNode Lightning (after Worker code is deployed)

Do **not** paste keys into chat. Do **not** copy the Intelligence invoice key onto `plebly-api`.

1. `OPENNODE_WITHDRAW_KEY` = the Plebly withdrawal-permission key. **No IP whitelist**.
2. Invoice-permission key on the **same Plebly OpenNode account** → `OPENNODE_API_KEY`.
3. Dashboard: auto-settle off; webhook on the live Worker origin `/lightning/webhook`.
4. Confirm live on-chain withdraw min/fee (working number **200k sats + 1%**).
5. LN stays off on signet until a mainnet Worker + one sweep UTXO on escrow.

```bash
cd workers
npx wrangler secret put OPENNODE_API_KEY
npx wrangler secret put OPENNODE_WITHDRAW_KEY
```

---

## Part B — Mainnet launch (human, after signet is good)

Do not flip until Part A spend path, **A2b bounty PSBT rehearsal**, and B2 keyholders are acceptable. Flip **must** leave the Worker in valid **multisig** mode (descriptor + map present, `TEST_ESCROW_ADDRESS` absent) or traffic is refused.

### B1. Fee address + Completeness

1. Publish mainnet fee address in `PARAMETERS.md` (replace `TBD` with a real `bc1…`).
1b. Assign `FEE_RECEIVE_XPUB` or `FEE_ADDRESS_MAP` — that is the unique-receive toggle (`/health` `fee_address_mode=unique`).
2. `npx wrangler secret put SUBMISSION_FEE_ADDRESS`
3. GitHub vars on `Plebly/proposals`: `SUBMISSION_FEE_ADDRESS`, `BITCOIN_NETWORK=mainnet`, `MEMPOOL_API=https://mempool.space/api`
4. Confirm fee gate on PRs no longer skips; all-zero fee txids fail on mainnet

### B2. Keyholders + escrow map — YOU (cannot be automated)

1. Name **five** keyholders; ≥2 hold no other formal Plebly role.
2. Fill production roster + 3-of-5 descriptor / xpubs in `KEYHOLDERS.md`.
3. Sparrow-derive receive addresses for indices you will allocate (`0`, `1`, …).
4. Secrets: `ESCROW_DESCRIPTOR`, `ESCROW_ADDRESS_MAP` (`{"0":"bc1…",…}`).
5. Same KH set, second script: `REVIEWER_ESCROW_DESCRIPTOR` + `REVIEWER_ESCROW_ADDRESS_MAP`. Half-set fails closed. Both unset = stand-in (signet-ok, not a real dispute path).
6. Optional: `KEYHOLDER_POOL_ADDRESS` (else ops).
7. **Remove** `TEST_ESCROW_ADDRESS` / `TEST_SUBMISSION_FEE_ADDRESS` from Worker vars.
8. Watch `/health` `escrow_map_remaining`; refresh the map before exhaustion.

Keyholders stay **out of band forever** (Sparrow). There is no Worker election UI for keys — by design. Worker combines bounty partials and **never broadcasts** them.

### B3. Bootstrap reviewers

Same five-seat rule if not already seeded with identities you will keep on mainnet. Do **not** reseed with different ids (rejected once five bootstrap seats exist).

### B4. Flip + verify

```bash
cd workers
cp deploy/mainnet.env.example deploy/mainnet.env
# fill PROPOSALS_SUBMISSION_FEE_ADDRESS=bc1…
./scripts/flip-to-mainnet.sh --env deploy/mainnet.env --confirm
npm run smoke:mainnet
```

Confirm:

| Check | Expect |
|-------|--------|
| `/health` | `network=mainnet`, `escrow_mode=multisig`, `escrow_ready=true`, `escrow_descriptor_set=true`, `escrow_test_address_set=false`, `escrow_map_remaining≥1`, `lightning_enabled=true` (unless forced off) |
| `/claims/params` | `fee_address_mode=unique`, published ops `bc1…` (not `tb1…`) |
| Pages | `VITE_BITCOIN_NETWORK=mainnet` rebuild + deploy |
| Allocate | `escrow_mode: "multisig"`, unique map address |
| First LN smoke | After OpenNode secrets: a donation that can wait for the 0.002 BTC sweep. **Direct only** — bounty apply is on-chain. |
| First `outcome: completed` | Monthly / direct path. Includes `decision_id` + `platform_fee` advisory; cosign release in Sparrow. Still 403 until multisig. |
| First bounty settle | Worker-built branch PSBT; humans broadcast in Sparrow; dual-ack or hook records txid. **Not** monthly `completed`. |

### B5. Soft / deferred (not v1 launch blockers)

| Item | Stance |
|------|--------|
| In-Worker descriptor → address derive | Deferred — Sparrow map |
| Automated refund batching (**direct**) | Deferred — register + keyholder batch |
| Bounty pool refund | Shipped — `refund` / `timelock` / `reserve_refund`; signed in the same sitting, then Broadcast |
| Multisig PSBT signing / bounty broadcast in Worker | Keyholders sign on a device. Bounty branch PSBTs are combined by the Worker and broadcast in Sparrow; the Worker never broadcasts those. Monthly and direct disburse broadcasts only when a keyholder clicks Broadcast |
| Community parameter votes | Deferred — publish rules in `PARAMETERS.md` first |
| Keyholder replacement process | Human / Q21 stall runbook only |

---

## Quick priority order

**Signet (now)**  
1. Confirm dedicated fee receive is live (`tb1qehu65…` + CI var)  
2. Set allocate-on-merge `secrets.PLEBLY_HOOK_SECRET` if not already  
3. Faucet + exact fee/bond + fund escrow to claim floor  
4. **A2b bounty PSBT rehearsal** — one Ledger sitting, one SeedSigner sitting, then manual Broadcast (flip gate)  
5. **Bootstrap five reviewers** (blocker for any human quorum)  
6. Optional: Anthropic / X / Nostr; exercise extension + listing challenge + removal  
7. Remember: no monthly `completed` release until multisig mode. A2b does **not** need that gate.  

**Mainnet (later)**  
1. **KEYHOLDERS** + Sparrow maps (primary + reviewer escrow); remove `TEST_ESCROW_ADDRESS`  
2. Mainnet fee in PARAMETERS + secrets/vars  
3. `flip-to-mainnet.sh` + `smoke:mainnet` (`escrow_mode=multisig`)  
4. First allocate + LN smoke (direct) + first bounty Broadcast + first monthly cosigned `completed`  

---

## Explicit non-goals for humans right now

- Do not invent KEYHOLDERS xpubs in git without a real ceremony  
- Do not seed bootstrap with throwaway ids (seats are permanent)  
- Do not invent a mainnet fee `bc1…` — paste a real ops wallet address  
- Do not expect the OpenNode/Boltz Lightning rail on the default signet deploy. Creator Lightning Address gifts are on while `SIGNET_ONLY` is off  
- Do not set `TEST_ESCROW_ADDRESS` together with descriptor/map (Worker refuses all traffic)  
- Do not expect `outcome: completed` to succeed while `escrow_mode=single-key-test`  
- Do not use `force: true` on real money without a written incident note + `force_note` (mainnet also needs `ALLOW_FORCE_OUTCOME=true`)  
- Do not expect parameter-change ballots — not live by design  
