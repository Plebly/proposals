# Parameters

Fixed at first public submission. Changes require a public process and thirty-day notice.

Community parameter votes are not live. Any future ballot system is volume-gated and cannot change these parameters until its rules and activation process are published.

New listings pay the builder at the address on the listing. The listing fee is off while `LISTING_FEE_ENABLED` is false in `workers/src/lib/platform-config.ts`. The 10,000 sat amount below is what that fee charges when the switch is on. A listing stamped multisig, or a listing that already has an escrow address, keeps the bond, the pot, the keyholder signature, and the claim clock. The fees and floors below apply on that escrow route.

**Canonical machine source:** [`parameters.json`](./parameters.json). After editing it, run `npm run parameters:sync` to refresh this file and generated TypeScript in `workers` / `plebly.fund`.

<!-- parameters:generated:start -->

## Section VII (launch-locked)

| Parameter | Value |
|-----------|-------|
| Submission fee | 10,000 sats (exact, non-refundable) |
| Platform fee | 3% platform + 2% keyholders (5% of the monthly disbursed set; 500,000 sats cap per signing keyholder) |
| BDI fee | 1% of disbursed set (Bitcoin District Initiative fiscal sponsorship) |
| Reviewer reserve | 2% of frozen allocations (structured funding output) |
| Endowment grant cap | one cycle, or the claim floor |
| Milestone threshold | 1,000,000 sats |
| Claim window | 90 days from claim acceptance |
| Claim extension | One 30-day extension via reviewer supermajority |
| Delivery window (direct proposals) | 90 days from escrow allocation |
| Proposal type default | `bounty` (missing field → bounty) |

### Claim floor by network

| Network | Claim floor | Notes |
|---------|-------------|-------|
| Signet | 10,000 sats | Temporary lower floor for faucet-friendly signet testing; restore toward mainnet value before launch. |
| Mainnet | 100,000 sats | Launch minimum |

Machine-readable source: [`parameters.json`](./parameters.json). Edit that file, then run `npm run parameters:sync`.

## Ratified (pre-launch process defaults)

| Parameter | Value |
|-----------|-------|
| Active funding window (Q5) | 180 days from escrow address allocation |
| Funding window extension (Q5) | One 90-day extension via reviewer vote |
| Idle claimable → contributor ballot (Q54) | 365 days with no claim → `abandoned_vote` |
| Redirect / underfunded ballot (Q18) | Options `extend` \| `refund` \| `redirect:<id>`; 1 claimed contributor identity = 1 vote; quorum = majority of distinct contributors (or all if &lt;3) |
| Badge: Notable Contributor | 21,000 sats (per proposal) |
| Badge: Major Contributor | 100,000 sats |
| Badge: Patron | 1,000,000 sats |
| Submission fee confirmations | 1 |
| Funding / badge / vote confirmations | 3 |
| Completion finality confirmations | 3 |
| Core annual gap | 2,100,000 sats |

Signet fee/bond receive (live): `tb1qehu65p8nw83kmg34ufdzelkjrk7ayslv6adqw2` (Workers `TEST_SUBMISSION_FEE_ADDRESS`, CI `vars.SUBMISSION_FEE_ADDRESS`). Mainnet fee address remains TBD until ops publishes a `bc1…` (Workers `SUBMISSION_FEE_ADDRESS`).

## Claim abuse mitigations (provisional)

See `plebly.fund/docs/claim-abuse-mitigations.md` (risk register). Changes require the same public process and thirty-day notice.

| Parameter | Proposed default |
|-----------|------------------|
| Claim bond | 10,000 sats (exact, to submission-fee / ops fee address) |
| Max active claims | 1 (pending + exclusive claimed / in_review) |
| Claim pending TTL | 72 hours |
| Reclaim cooldown | 30 days (after expiry, final_rejected, or abandoned release) |
| Claim checkpoint day | 45 (from claim acceptance) |
| Claim checkpoint grace | 7 days |
| Claim abuse escalation threshold | 2 (expired/abandoned without completion → 2× bond) |
| Max site claim PRs per day | 10 (Worker global) |
| Identity relink cooldown | 7 days |
| Default claim mode | `proposer_select` (`first_bonded` \| `proposer_select`) |
| Claim application window presets | 3 / 7 / 14 / 30 / 90 days (`proposer_select`) |
| Default application window | 7 days |
| Claim decision grace | 3 days (then auto-award earliest bonded) |
| Max claim applications | 10 per proposal |
| Max claim collaborators | 5 (credit-only) |

<!-- parameters:generated:end -->

### Bond rules

These rules are the escrow route: a multisig stamp, or an escrow address with no stamp.

- The bond is 10,000 sats to the **submission fee / ops fee address**. It sits outside the project pot, so it stays off the claim floor.
- Paid at **apply** (bond verified sync). The awarded builder’s bond stays locked for the delivery lifecycle.
- Keyholders return it when status reaches `completed`, and for applicants who are rejected, withdrawn, or auto-lost.
- The bond is forfeited on claim-window expiry, an abandoned release after a missed checkpoint, or bond fraud.
- A bond txid can be used once.
- The application window for `proposer_select` starts when the listing becomes **claimable** (the claim floor is met).

### Suspension (last resort, public)

Temporary claim suspension may be set for: bond fraud, fee/bond txid replay, or sustained rate-limit evasion. Reason is always public on the profile. No silent bans.

## Addresses (TBD before launch)

| Role | Address / descriptor |
|------|----------------------|
| Submission fee (signet) | `tb1qehu65p8nw83kmg34ufdzelkjrk7ayslv6adqw2` — dedicated plebly-sparrow receive; smoke escrow stays `tb1qhj27…` |
| Submission fee (mainnet) | `TBD` (`bc1…`) |
| Platform ops (fee receive) | Same as submission fee unless published separately (3% platform + 2% keyholders of the monthly disbursed set; 500k sat cap per signing keyholder; Worker returns advisory sats) |
| Claim bond receive | Same as submission fee unless published separately |
| Escrow receive descriptor template | See `KEYHOLDERS.md` |

Publish mainnet fee address here, then set Worker `SUBMISSION_FEE_ADDRESS` + GitHub `vars.SUBMISSION_FEE_ADDRESS` (see [`docs/mainnet-launch-ops.md`](docs/mainnet-launch-ops.md) §A).

## Network

| Mode | Chain | Funding |
|------|-------|---------|
| **Now** | Signet | New listings pay the builder. Escrow listings use the published 2-of-3 descriptor (`ESCROW_DESCRIPTOR` + `ESCROW_ADDRESS_MAP`). The shared `TEST_ESCROW_ADDRESS` is retired. Pre-cutover listings keep their single-key addresses — see `ESCROW_INDEX.md` and `docs/remaining-human-steps.md` |
| **Escrow route** | The network that listing uses | 2-of-3 until five seats; target 3-of-5 — see `KEYHOLDERS.md` |

Workers default: `BITCOIN_NETWORK=signet`, mempool `https://mempool.space/signet/api`. Numeric knobs (including per-network claim floor) live in `parameters.json`.

## Residual trust (Q21)

On an escrow listing, keyholders sign. There is no on-chain timelock on that signature. The stall clock starts at `disburse_ready`. Public notices use seat numbers. Ops follows `docs/keyholder-stall-runbook.md` (day 7 public log, day 14 incident, and the `/escrow/stall` banner). Replacement is a 30-day descriptor notice, and the same package waits. Changing that mechanism takes a public process with at least 30 days’ notice.

## Reviewer arbitration (ratified, payout not live)

Default bounty close: proposer “This is done” → 7-day confirmed-donor flag window → cron auto-`completed` if quiet. One flag opens unpaid `deliverable_confirm`. Dispute ballots (`second_review`, `listing_challenge`, `claim_extension`) are **10,000 sats per yes/no vote cast**, accounted from forfeited claim bonds (same fee-address UTXO set until a later split). Abstain pays 0. Worker/PSBT payout is not implemented. Quiet donors are residual: they were notified; silence authorizes release.
