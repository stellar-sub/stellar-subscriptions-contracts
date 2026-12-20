# Changelog

Notable changes to the contracts. Contract error codes and status
discriminants are append-only and never renumbered.

## Unreleased

### Interface summary (0.2.0)
- Subscription entry points added since 0.1.0: `subscribe_simple`,
  `subscribe_until`, `batch_charge_soft`, `charge_status`, `is_chargeable`,
  `remaining_cap`, `get_by_subscriber`, `get_by_merchant`; registry status
  `STATUS_MERCHANT_ENDED`. See the Added list below for details.
- Errors are append-only; see `docs/errors.md` for the current codes
  (for example `InvalidExpiry`, `ListTooLarge`, `PageSizeTooLarge`).
- Release tags: `.github/workflows/release.yml` runs on any tag matching
  `v*` (for example `v0.2.0`), builds the three contract wasm files with the
  pinned toolchain and attaches them to a GitHub release. Tag format is
  `v<major>.<minor>.<patch>`.
- Maintainers tag with: `git tag -a v0.2.0 -m "Interface 0.2.0" && git push origin v0.2.0`

### Changed
- `get_plans_by_token` rejects a `limit` of 0 or above `MAX_PAGE_SIZE` with
  `InvalidPageSize`, matching the other plan page views and the documented
  behavior.
- **ABI break:** `subscribe` now takes a required `trial_ledgers: u32`
  argument. Callers compiled against the old signature (testnet scripts, CLI
  examples) must be rebuilt or they fail with a decode error.
  **Migration:** callers that don't need a trial should either call the new
  `subscribe_simple(env, subscriber, merchant, token, amount_per_period,
  interval_ledgers, total_cap, plan_id)` overload, which forwards to
  `subscribe` with `trial_ledgers = 0`, or pass `trial_ledgers = 0`
  explicitly to `subscribe`.
- **ABI break:** `get_by_plan_page`'s offset parameter is renamed from
  `start` to `offset`, matching `get_by_subscriber_page` and
  `get_by_merchant_page`. Generated clients and callers passing `start` must
  be updated.
- Page views now reject a `limit` above the contract's `MAX_PAGE_SIZE` with
  `Error::PageLimitTooLarge`, instead of letting the host fail with a budget
  error. Callers requesting more entries must page through the results.
- Plan views (`get_by_plan`, `get_by_plan_page`, and the plan subscription
  count) no longer list `Exhausted` or `MerchantEnded` subscriptions; only
  active, paused and cancelled subscriptions are returned. See
  [docs/subscription.md](docs/subscription.md).

### Added
- `subscribe_simple`: convenience overload of `subscribe` with no trial
  period, for backward-compatible callers.
- `batch_charge_soft`: charges many subscriptions in one call, skipping
  entries that fail instead of aborting the whole batch.
- Registry status `STATUS_MERCHANT_ENDED` for plans whose merchant has
  ended billing.
- `scripts/verify-testnet.sh` and `make verify`: prove CAP, INTERVAL and
  REVOCATION against a live deployment. 20 of 20 checks pass on Testnet;
  see [DEPLOYMENTS.md](DEPLOYMENTS.md).
- [SECURITY.md](SECURITY.md): guarantees, trust assumptions, known limits and
  how to report a problem.
- Tests: a subscriber can stop charges by zeroing the token allowance, an
  allowance below one period blocks charging until restored, the allowance
  caps charges even when the cap would allow more, and a token that panics
  cannot stop a subscriber from cancelling.
- CI runs the invariant fuzz test 500 cases deep; `PROPTEST_CASES` sets the
  depth locally (default 48).

## 0.1.0 (Testnet, 2026-09-15)

### Added
- **Subscription** contract: `subscribe`, `charge`, `cancel`, `pause`,
  `resume`, `refresh_allowance`, views, and events for every state change.
  CAP, INTERVAL and REVOCATION enforced in `charge()` with checked arithmetic.
- **Plan** contract: merchant billing plans with deactivation.
- **Registry** contract: plan and subscription index with aggregate stats,
  writable only by the linked contracts.
- `scripts/deploy.sh`: deploy, initialize and link all three, with an
  optional live demo.

### Fixed
- Allowance expiry is aligned to a ledger window so the `approve` a wallet
  signs during simulation still matches when the transaction lands. Before
  this, `subscribe` passed simulation and then failed on submission.
