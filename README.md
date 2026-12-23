# After the write, who sees the change?

> **Licence change · MITNC-1.0**  This release introduces MITNC-1.0 for the original wording of the research notes and protectable layout of the retest worksheet. This change excludes facts, APIs, linked sources and third-party material. [Licence](LICENSE) · [Scope](LICENSE_SCOPE.md)

**Five observations from a single macOS test session** · [中文](README.zh-CN.md) · [Retest worksheet](recheck.csv)

A stored number changed from 1 to −1. One reader still showed 1. A second reader showed −1. Both were looking at the same record.

That small disagreement is the starting point for these notes. Each case changes one part of the experiment, such as the context used for a read or the identity of a view. Each conclusion stops at the tested configuration.

## One record, two answers

A disposable Core Data model required a nonnegative count. Two separate local SQLite stores started with identical synthetic rows. Only the first row was targeted. The untouched row stayed at 1 throughout.

| How the test wrote the first row | What a reader observed |
|---|---|
| Ordinary save, count −1 | Save failed. After rollback the value was 1. |
| Ordinary save, count 2 | A separate context read 2. |
| Batch update, count −1 | The operation reported one affected object. A new context read −1. The previously loaded object still held 1. |
| Merge the changed object ID into the original context | The loaded value became −1. |

This separates two questions. Did the write honor the model constraint? When did an existing reader see the stored value? A successful merge answered the second question while leaving the invalid value in place. The archived [Core Data batch update guide](https://developer.apple.com/library/archive/featuredarticles/CoreData_Batch_Guide/BatchUpdates/BatchUpdates.html) provides background on those two behaviors.

**How to check it again.** Start from two empty test stores. Seed the same pair of rows in each. Load the first row before updating. Run the ordinary and batch paths separately, then compare the edited object, a fresh fetch and the untouched row before and after merging. Keep validation failures separate from read-back results. Use disposable data only.

## Four more ways to change the reader

| Case | Recheck with synthetic data | Observed in this session | Still open |
|---|---|---|---|
| SwiftUI state | Mount three child views in a hidden host. Change their values through bindings. Rebuild once with the same identity and again with a new identity. | The edited values survived the first rebuild. With new identities the views took values from their then-current defaults or initializer arguments. | Visible editing, different tools and older runtimes. |
| File wrapper names | On a case-insensitive volume, pack two distinct payloads with names differing only in case. Try dictionary construction and incremental addition. Write, reopen and compare payloads. | Both constructions assigned distinct keys before writing. Both payloads survived reopening. | The exact replacement spelling and behavior on case-sensitive volumes. |
| Persistent document | Save two rows containing Unicode text. Reopen using a new document, context and coordinator within the same process. | Both rows matched the saved content. | A full application restart, interactive cancellation and recovery after termination. |
| SwiftData migration | Use three separate processes to seed two rows, add one optional field and verify the updated local store. | The original keys and titles survived. The third process saw the assigned field values. | Removing fields, failed migration recovery, downgrades and cloud synchronization. |

The document and migration examples deliberately differ in scope. A new object in the same process and a new process are useful checks for different questions.

## Scope and provenance

- Recorded on **2026-10-23**, reviewed on **2026-10-25**, summarized on **2026-12-15**. One M1 Mac mini, 16 GiB, native arm64, macOS 27.0.1 (26A434). The recorded tools were Xcode 27.1 (27A9275), macOS SDK 27.0 (26A425) and Swift 6.4 where applicable.
- The session provides observations on that machine. A deployment target alone supplies no evidence of a run on an older system. No across-version compatibility rating was calculated. These notes contain no new native test run.
- For a retest, fill in one copy of the [blank worksheet](recheck.csv) per environment. Record what you actually saw, including skipped checks. Use synthetic values and general platform details. Omit device identifiers, account data and machine paths.
- Independent, AI-assisted research notes based on a prior test record. The experiment descriptions are intended for independent reconstruction. Original logs, native probes, SDK materials and third-party samples are excluded. No affiliation with or endorsement by Apple is claimed.
- **Archival snapshot.** There is no commitment to updates, issue response or support for later releases.

## Maintenance and contributions

This is an archival snapshot. The maintainer has limited time and may use AI tools to edit or reorganize the notes. Corrections, reproduction steps and anonymized observations are welcome as issues or pull requests. The maintainer will review them as time permits.
