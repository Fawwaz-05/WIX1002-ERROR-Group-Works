# Feature 1 Savings and Available Balance Updates — Detailed Design Draft

| Metadata | Details |
|---|---|
| Project | Smart Student Budget Tracker |
| Owner | Amzar — Feature 1 |
| Status | DRAFT — Khairul selected Option A; detailed protocol and implementation contract require review |
| Scope | Shared persistence coordination for Feature 1 operations that update more than one financial file |

## 1. Purpose

This draft details a proposed recovery-journal approach for operations that update more than one persisted file. It preserves Feature 1 service ownership and financial calculations. It does not approve the detailed protocol or authorise implementation yet.

The immediate functional requirement is Section 9.4 of `FEATURE_1_FINANCIAL_TRACKER.md`: deleting a funded custom target requires the user to choose whether its balance moves to Unallocated Savings or Available Balance. The Unallocated Savings path is implemented. The Available Balance path, Savings Interest allocation, and transaction-plus-ID-counter writes need coordinated persistence.

## 2. Requirements to preserve

- Internal transfers are not Income or Expense.
- A funded target deletion offers the two destinations specified by the functional specification.
- Each operation preserves the total balance and rejects a negative Available Balance or source savings bucket.
- Savings Interest is recorded only when received and contributes to Total Income; its selected destination receives the same amount.
- An incomplete operation must recover to one consistent saved state before financial data is loaded.
- Corrupt or incomplete recovery data must be preserved and reported; it must not be silently replaced with empty data.
- The shared coordinator handles persistence only. Feature services retain validation, financial rules, and record ownership.

## 3. Options and review decision

### Option A — Coordinated updates with a recovery journal

Keep domain records in their owning files. A shared coordinator stages complete replacements, records a journal, replaces affected files, and can restore or complete the operation after a failure.

**Pros:** Preserves existing service and data ownership; supports atomic updates across existing Feature 1 files; can be reused for other agreed multi-file operations.

**Cons:** Requires recovery, backup, locking, and failure-testing logic; all affected writers and startup loading must use the coordinator.

### Option B — One canonical financial-event file

Store each cross-bucket movement once and derive affected balances from that event.

**Pros:** Reduces duplicate writes for transfers; gives each event one audit source.

**Cons:** Requires broader changes to Account Book, Savings, and Financial Summary calculations and data migration.

### Option C — Record the cash side as a Financial Adjustment

Use the existing adjustment ledger for the Available Balance side and a savings record for the Savings side.

**Pros:** Reuses existing files.

**Cons:** Mislabels an internal transfer as a manual correction and still requires an atomic multi-file write. Not recommended.

Khairul approved **Option A** in PR #17 on 2026-12-03. That review selected the architecture only; the detailed recovery protocol and implementation contracts remain subject to review.

## 4. Persistence Coordinator responsibilities and candidate interface

The coordinator is a shared persistence service. It must:

1. Serialize coordinated writes so two operations cannot prepare against the same old state and overwrite one another.
2. Obtain the exclusive operation lock before candidate snapshots are prepared and hold it through disk commit and in-memory state publication.
3. Accept complete replacement contents for every affected file; it must not interpret financial fields or make business decisions.
4. Validate that changed paths are unique, canonical, and inside the configured application data root.
5. Create staged files and backups, write and update the journal, replace target files, and recover incomplete operations.
6. Return success only after the `COMMITTED` state is durably recorded. A cleanup failure after that point leaves a committed operation for startup cleanup, not a failed financial operation.

Candidate API for review:

```java
interface PersistenceCoordinator {
    void execute(CoordinatedOperation operation) throws IOException;
    void recoverBeforeLoad() throws IOException;
}

interface CoordinatedOperation {
    FileChange[] prepare() throws IOException;
    void publishCommittedState();
}

record FileChange(Path target, byte[] completeContents) { }
```

`prepare()` runs under the coordinator lock. Feature services validate the requested action and return complete serialized candidate snapshots without writing the target files. After the coordinator records `COMMITTED`, `publishCommittedState()` swaps the already-validated candidate arrays into the owning stores. It must be a no-I/O, non-failing state publication step. If publication unexpectedly fails, the owning service must be marked unavailable and reloaded from the committed files before another operation.

The concrete class names and method signatures are proposals. The backend owners must confirm coordinator ownership, the configured data root, locking scope, and whether the project remains single-process.

## 5. Journal and staging format

Use one active journal at a time under the configured application data root. A transaction-specific directory stores the staged new snapshots and backups. All coordinated files and the journal must be on one filesystem so individual replacement can use atomic moves where supported.

Candidate journal rows, using the project's escaped UTF-8 pipe-delimited convention:

```text
PENNY_WISE|1|PERSISTENCE_JOURNAL
STATE|<operation-id>|PREPARED
FILE|<relative-target>|<existed-before>|<backup-path-or-\N>|<staged-path>|<old-sha256-or-\N>|<new-sha256>
```

The `STATE` row changes to `COMMITTED` after every target contains its new snapshot and the replacement is verified. Paths are relative to the data root. The coordinator rejects absolute paths, path traversal, duplicate targets, unsupported journal versions, and files outside the data root.

Before writing `PREPARED`, the coordinator writes the complete staged snapshots and copies each existing target to its backup. It verifies each staged and backup file against its recorded SHA-256 digest and forces file contents to storage where the platform supports it. For a target that did not exist before the operation, `existed-before` is false and no backup path is recorded.

The journal itself is written to a temporary sibling, flushed, and replaced with `ATOMIC_MOVE`. If the data root does not support atomic journal replacement, the coordinator refuses the operation before changing any target. A journal write that fails before `PREPARED` leaves all targets untouched. Unreferenced staging directories from a crash before `PREPARED` may be cleaned only after startup confirms no journal references them.

## 6. Commit, rollback, and recovery procedure

### Commit

1. Acquire the exclusive in-process operation lock and an OS-level lock for the data root. Keep both until the operation finishes.
2. Run the operation's `prepare()` method under the lock. Validate the snapshot set and stage each complete replacement.
3. Preserve backups for existing target files. Verify staged files and backups, then atomically publish the `PREPARED` journal.
4. Replace targets one by one from the staged snapshots. Keep staged copies intact so recovery can replay them. Verify each replacement digest.
5. Atomically update the journal state to `COMMITTED`. This is the commit point.
6. Publish the candidate in-memory state while still holding the lock.
7. Remove backups, staged snapshots, and the journal. If cleanup fails after the commit point, return success and leave the committed journal for startup cleanup.

If an error occurs after `PREPARED` but before `COMMITTED`, attempt to restore every original target from backup, or delete the target if it did not exist before. Verify the restored state before removing the journal. If rollback fails, retain the journal and recovery files, block further financial operations, and report that recovery is required.

### Startup recovery

Recovery runs before any opening balance, transaction, ID counter, adjustment, savings, or other financial store is loaded.

- **`PREPARED`:** roll back. Each target must match either its recorded old or new digest. Restore the backup for a previously existing target; delete a newly created target. Verify the result matches the old state.
- **`COMMITTED`:** roll forward. Each target must match either the recorded old or new digest. Replace old targets from the staged new snapshot and leave already-updated targets in place. Verify every target matches the new digest.
- After successful rollback or roll-forward, remove transaction recovery files and the journal, then allow normal file loading.
- If the journal, required backup/staged file, path, or digest is invalid, preserve all evidence, stop startup before financial data is used, and report a recovery error. Do not create replacement empty files.

Recovery must be idempotent: it can be interrupted and safely retried. Individual file replacements use `ATOMIC_MOVE` when supported. A fallback replacement is allowed only while the journal and backups remain intact and recovery will run before any store is read. Power-loss durability of directory metadata must be validated on the target operating system because Java does not expose a portable directory-flush guarantee.

## 7. Candidate Feature 1 operation mapping

The owning service prepares all related snapshots and invokes the coordinator once:

| Operation | Candidate files in one coordinated update |
|---|---|
| Transaction creation with a new ID | `transactions.txt` and `id_counters.txt` |
| Funded target deletion to Available Balance | `savings.txt` and the approved internal-transfer record file |
| Savings Interest received and allocated to a Savings bucket | `transactions.txt` and `savings.txt`, unless review selects one canonical record that safely derives both effects |

The internal-transfer record is a separate financial event, not a Financial Adjustment or Income/Expense transaction. Candidate fields are: stable transfer ID, date, source bucket and optional source target ID, destination bucket and optional destination target ID, positive amount, and operation reason/reference. The account-book cash effect and savings-bucket effect must derive from the same transfer identity so the amount is not counted twice.

The exact transfer-file path, record schema, shared ID allocation, Savings Interest role fields, edit/delete rules, and whether any event can safely be canonical in one existing file remain implementation-contract decisions for backend review.

## 8. Failure-injection test plan

Tests use temporary directories and synthetic balances. The coordinator should expose a package-private failure hook or equivalent test seam; production behavior must not depend on test configuration.

| Injected failure point | Expected result |
|---|---|
| During snapshot preparation or staging, before `PREPARED` | No target changes; no operation reported successful |
| After `PREPARED`, before any target replacement | Immediate rollback or startup rollback restores the old state |
| Between replacement of the first and later targets | All old files restored; no partial financial state exposed |
| After all replacements, before `COMMITTED` | Roll back to all old files; operation did not commit |
| After `COMMITTED`, before cleanup | New state remains authoritative; restart recovery completes cleanup |
| During rollback or recovery | Journal and evidence remain; financial stores stay unavailable until retry succeeds |
| New target file created then rollback | Newly created file is removed |
| Missing/corrupt journal, backup, or staged file | Evidence is preserved, startup fails closed, no empty file is created |
| Duplicate or out-of-root target path | Reject before any target is changed |

For every successful commit, reload all affected stores and assert they represent one operation exactly once. For every failure before `COMMITTED`, reload and assert the prior state remains intact.

## 9. Decisions still required before implementation

1. Khairul and affected backend owners review the coordinator interface, ownership, locking scope, and single-process assumption.
2. Approve or revise the journal rows, digest checks, filesystem assumptions, and `PREPARED` rollback / `COMMITTED` roll-forward rules.
3. Approve the internal-transfer record location and schema, including how Account Book displays the cash effect without treating it as Income or Expense.
4. Confirm Savings Interest transaction fields, destination representation, and edit/delete rules.
5. Confirm startup recovery ordering and the user-visible fail-closed response for unrecoverable data.
6. Confirm which multi-file Feature 1 operations are included in the coordinator's first implementation slice.

## 10. Implementation boundary

This document remains a proposal. Do not implement the coordinator or the Available Balance deletion route until this detailed protocol and the operation-specific record contracts are reviewed. Existing savings-only Phase A operations remain independent and may continue.

## 11. Review checklist

- [x] Khairul selects Option A in PR #17.
- [ ] Amzar reviews this detailed protocol.
- [ ] Khairul and affected backend owners review the recovery and record contracts.
- [ ] Detailed protocol is approved before implementation begins.
