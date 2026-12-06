# Elory Android — Session and Sync Architecture Review

**Date:** 2026-12-06  
**Status:** Read-only audit completed; implementation gate not yet passed  
**Target branch:** `work/elory-source-recovery-2026-12-06`  
**Production changes:** None. No Android application source, Supabase schema, store deployment, or `main` branch was modified by this review.

## 1. Verified source and build provenance

- PR #54 remains open, Draft, and unmerged. Its base is `main` at `3881310383255a751b0cc91bd4a0025229ca7c59`; its head is `ec52cac5c2da1945f016ccb4c0a622aecf49982a`.
- `Elory_Dashboard_Build_Ready.zip` is present at the repository root. Its Git blob is `96a5fb89f40bba6c028b9f76fde3781b9e428c8f` (240,930 bytes), identical on `main`, PR #54 head, and the earlier source-inspection branch.
- The PR build workflow extracts that archive and then executes a long sequence of Python transformations and patch files before exporting `Elory-Dashboard-Patched-Source.zip`. The patched artifact is therefore a build output, not the raw source archive.
- A dedicated raw-source export completed successfully: [workflow run 47663404033](https://github.com/islamilnemrawi/pinky--dashboard/actions/runs/47663404033). Artifact SHA-256: `927e1a425471dcb4eb8e31f5ccb0c5470220f54c61c19b14b8d57710459f1561`.
- Raw project: 87 files / 53 Kotlin files. Patched project: 117 files / 69 Kotlin files. Comparison: 37 common files unchanged, 50 common files modified, 30 files added, zero raw-source files missing from the patched output.
- Both source archives lack `gradlew` and `gradle-wrapper.jar`. The current CI installs Gradle 9.3.1 and uses JDK 17. The APK package identity must remain `com.pinky.dashboard`.
- The export workflow only verifies and exports source. It is not an Android unit-test run or an APK build.

## 2. Confirmed defects in the current session path

### 2.1 Retryable failures are treated as revoked sessions

`initializeAuthSession()` clears the stored session, push-registration preferences, notifications, and every Room table when:
- token refresh returns `false`, including timeout, offline, and HTTP 5xx;
- the staff-profile request fails for any reason, including 5xx or network failure;
- Supabase configuration is invalid.

Only explicit credential rejection or confirmed staff authorization revocation should trigger security cleanup. A transient server/network failure or local configuration defect is not proof that credentials are revoked. This implementation can erase the offline cache during an outage.

### 2.2 Cancellation is swallowed in nested layers

`loadAuthorizedStaffProfile()` catches generic `Exception` and returns `Result.failure`; this also catches coroutine `CancellationException`. `performTokenRefresh()` and parts of the repository sync path also catch broad exceptions. Cancellation must propagate unchanged so logout, account switching, and lifecycle cancellation can actually stop the old work.

### 2.3 Session state is mutable global state without one transition owner

- Constructing `AuthRepositoryImpl` sets global `SupabaseClient.isSessionReady = false`. FCM constructs another repository instance, so object construction itself can change process-wide auth readiness.
- Authentication restore, login, logout, token refresh, FCM, ViewModel timers, and sync manager work can overlap.
- A late profile response or sync can complete after logout/account switching. There is no monotonic session generation checked immediately before persisting the restored user or committing Room data.

### 2.4 The sync manager does not serialize sync operations

`OrderSyncManager.syncLock` protects its job bookkeeping, not the network sync itself. Multiple callers can enter `orderRepository.syncOrders()` concurrently. The ViewModel also performs its own centralized sync, and FCM runs a third path directly through `OrderRepositoryImpl`.

Cancellation alone is insufficient: an old request may already be completing while a new account is becoming active. Both identity and session generation must be checked before any local commit.

### 2.5 FCM owns work outside a durable lifecycle

The patched FCM service performs session restore synchronously with `runBlocking` and a 10-second timeout, then launches a separate order sync in a service-owned scope. It bypasses the application sync coordinator and can race with logout/account switching. The background sync is not guaranteed to outlive the short service callback lifecycle. The FCM callback should parse/validate the event and schedule durable work; it should not initialize auth or independently fetch the entire order set.

### 2.6 Full offset pagination is not a safe long-term change feed

The current order sync fetches every order on every run using offset pages ordered by `created_at.asc,id.asc`, then replaces the entire Room order cache. The live Supabase schema currently has no `orders.updated_at` column and no order trigger that maintains one. It is therefore incorrect to implement an incremental `updated_at` cursor only in Android.

Offset pagination can skip or repeat rows when rows are inserted/backfilled while pages are being read. Full replacement is safe only after all pages succeed, but overlapping syncs can still allow an older snapshot to win. At scale this also transfers the full order history every minute/five minutes.

## 3. Read-only production schema observations

Supabase project `dmttevcncsxzbamazmmq` was inspected read-only:
- Project status: `ACTIVE_HEALTHY`.
- `public.orders` has no `updated_at` column. Its current indexes include `created_at` and `(user_id, created_at)`; there is no sync sequence/change-log table in the inspected public schema.
- The `orders` table has a number of business triggers (inventory, Prime lifecycle, coupon, paid-order guard, push notification, identity/sequence). Any future order change-tracking trigger must be designed and ordered carefully so it does not alter these existing behaviors.
- `dashboard_push_devices` has 971 rows: 1 active, 970 inactive, 1 distinct user. No cleanup was performed.
- `register_dashboard_push_device(text,text)` is a SECURITY DEFINER RPC with an explicit `auth.uid()` null check; execute privilege is granted to `authenticated`, not `anon`. The table has owner-scoped SELECT/INSERT/UPDATE/DELETE RLS policies. The Android app currently registers but has no explicit token-removal API path on logout. Do not delete inactive device rows as part of this repair.

## 4. Target architecture

### A. One app-scoped SessionCoordinator

Use one application-scoped owner for authentication transitions. It serializes restore/login/logout/account-switch with a coroutine `Mutex` and exposes an immutable `SessionSnapshot(userId, generation, state)`.

Required rules:
1. Increment the generation at every identity transition and logout.
2. Every operation captures the current UID and generation at start.
3. Before publishing a staff profile, saving refreshed credentials, posting a user-bound notification, or committing Room rows, verify the captured UID and generation are still current.
4. Do not mutate global session state from repository constructors. Readiness and authentication state are published by the coordinator after an explicit transition.
5. Do not expose remote write actions until the current session and staff permissions are verified.

### B. Typed restore outcomes; cleanup only for definitive security boundaries

Do not use a Boolean or generic `Result.failure` to collapse materially different states. Model at least:
- no saved credentials;
- active and verified staff session;
- invalid/expired/revoked credentials (confirmed refresh rejection);
- staff profile absent/inactive/unsupported role (confirmed authorization rejection);
- offline/timeout;
- server 5xx;
- configuration/contract failure;
- cancellation.

Clear credentials, push association, notifications, and UID-bound cache only for explicit logout, confirmed credential revocation, confirmed staff deactivation/authorization rejection, or a successfully authenticated account switch. Do not clear cache for network errors, 5xx, timeout, invalid local configuration, malformed responses, or cancellation.

For a previously verified account during a transient outage, retain that account's cache for read-only/offline presentation; disable network writes and any action that requires fresh authorization. Never display a prior account's cache to a different UID.

### C. One app-scoped OrderSyncCoordinator

All sources—manual refresh, ViewModel refresh, periodic work, and FCM-triggered work—must call the same coordinator. The coordinator owns:
- one serialization mutex for fetch/apply;
- session UID and generation checks before fetching and immediately before Room commit;
- cancellation on logout/account switch;
- idempotent event processing and retry policy;
- distinct outcomes for successful empty result, RLS/permission denial, retryable network/server failure, and revoked authorization.

Do not leave a second direct repository sync path in FCM or the UI timer. A single lock inside only one of the current callers is not enough.

### D. Durable FCM hand-off

Keep `onMessageReceived` short. Validate message type and target account, show a safe event notification where appropriate, and enqueue unique WorkManager sync work. The worker must re-check the session UID/generation before remote access and before local writes. Logout must invalidate/cancel pending work; an already running worker must fail its generation check. Token unregister should be idempotent and best-effort, with a local logged-out marker that blocks notifications even when offline. A later successful login should re-register the current FCM token for the new UID.

### E. Server-owned order change cursor before incremental sync

The live schema does not currently provide `orders.updated_at`; do not invent one in the Android DTO. Before changing Supabase:
1. Decide the canonical change-feed design (server-maintained `updated_at` plus tombstones, or an append-only `order_sync_events` sequence).
2. Ensure every insert/update/delete relevant to dashboard state produces an observable change.
3. Provide a stable high-water mark and cursor in a secured RPC so a client can page without offset drift.
4. Make replay idempotent and advance the local cursor only after the corresponding Room transaction succeeds.
5. Keep the initial snapshot and incremental feed separate; do not replace an already valid cache when a page fails or access is denied.

Given the existing order triggers and the lack of `updated_at`, this requires a separate Supabase migration review. No production DDL is approved in this document.

## 5. Required automated test matrix

### Authentication
- no saved credentials;
- valid unexpired credentials and active profile;
- refresh rejection (401/403) clears the old session/cache;
- refresh timeout/offline/5xx preserves credentials and cache;
- profile 404/empty/inactive/invalid role clears access and sensitive cache;
- profile 5xx/timeout preserves cache and exposes a retryable state;
- cancellation during refresh/profile lookup propagates and never invokes cleanup;
- configuration failure blocks remote operations without wiping the offline cache.

### Concurrency and account isolation
- two simultaneous restore calls serialize;
- login A → logout → login B while A's request is delayed;
- logout during a full order sync;
- FCM event arrives during logout;
- old worker completes after account B becomes active;
- manual, periodic, and FCM sync requests arrive together;
- no old-generation write can repopulate Room after cache clearing.

### Synchronization and data integrity
- multi-page initial snapshot;
- server-side insert while pages are fetched;
- update to an older order;
- deletion/archive tombstone;
- duplicate event replay;
- failure on a middle page leaves active snapshot/cursor unchanged;
- empty authorized dataset is distinct from permission denied and HTTP 5xx;
- large item payloads do not cause unbounded concurrent memory growth.

### Room and release
- export Room schema snapshots;
- migration tests using real fixtures for every supported version path from v3 through v10;
- verify both fresh-install and migrated schema defaults;
- keep destructive fallback until all supported legacy upgrade paths are proven safe;
- run the complete Kotlin unit suite and `:app:assembleDebug` in CI;
- verify the final APK still uses `com.pinky.dashboard` and installs as an update over the existing app.

## 6. Room observation correction

Migration 4→5 adds `primeRequested INTEGER NOT NULL DEFAULT 0`, while the current entity field defaults to `false` without an explicit `@ColumnInfo(defaultValue = "0")`. Treat this as a fresh-vs-migrated schema consistency item to normalize and test. It is **not** established as a guaranteed runtime migration failure: Room validates schema defaults when a default is explicitly declared in the entity. Keep the fallback migration policy unchanged until versioned schema tests exist.

## 7. Execution sequence and stop conditions

1. Preserve the raw ZIP and patched artifact as immutable audit inputs.
2. Consolidate or clearly define the canonical Android source path so application changes are not added as another opaque overlay to the existing script chain.
3. Implement typed auth outcomes and the session coordinator.
4. Implement the single sync coordinator and generation-guarded Room commits.
5. Move FCM hand-off to WorkManager and add token-unregister lifecycle handling.
6. Only after Android behavior is tested, prepare a separate Supabase migration for change tracking and verify its RLS, trigger ordering, grants, rollback, and query plans.
7. Run tests/build, inspect the exact diff, verify APK identity, and produce a draft PR for review.

**Stop conditions:** any unexplained source-file divergence, failed migration test, missing feature, test failure, stale-generation write, or changed production schema outside the approved migration plan blocks release. No PR merge, Supabase migration, APK publication, or store deployment is authorized by this review.
