# Local Progress, Retention, and Reset Requirements

**Status:** Approved product direction; technical implementation deferred
**Stage:** 3 — Adaptive Learning Engine

## 1. Two-part progress model

### Structured activity history

Keep a limited record of:

- Activity started, completed, paused, skipped, stopped, and revisited.
- Activity and concept identity.
- Support offered and used, where known.
- Parent assistance, only when explicitly identified.
- Observable interaction approaches, only when actually captured.

This helps parents understand what the child has explored. It is not a performance measure.

### Selected learning examples

Retain actual responses or concise interaction descriptions only for selected activities where they provide meaningful parent-facing value. Each activity must define what is retained, why it is useful, whether a concise description is sufficient, how it is presented, and its retention/deletion behaviour.

Do not retain every response by default or keep open-ended response histories indefinitely.

## 2. Parent observations

Parent observations are optional and separate from system events. Parents can add, view, edit, disregard, and delete notes using the approved categories. The interface must identify notes as parent-provided.

## 3. Local-first direction

The initial direction is local-first child profiles and progress. No account or cloud synchronisation is required for the first version.

The browser storage mechanism, encryption approach, and device-specific security controls remain technical decisions. Do not claim encryption or security at rest until implementation is verified.

## 4. Retention

- Keep structured activity history for descriptive progress and continuity.
- Retain selected learning examples only with an approved activity-specific reason.
- Keep parent notes until edited/deleted or the profile/application is reset.
- Do not retain voice recordings or speech transcripts.
- Do not collect exact duration by default.
- Do not create hidden progress histories after deletion.

No automatic expiry period is approved. A future retention schedule requires a clear purpose and parent-facing explanation.

## 5. Complete reset

Complete reset must remove:

- All local child profiles.
- All activity participation events.
- All selected learning examples.
- All parent observations.
- All saved interests, support context, or other information used for future suggestions.
- Derived summaries and cached data that could recreate removed progress.

The reset flow must explain what will be removed and require an intentional parent action. After reset, previous progress must not reappear.

## 6. Export and backup

Export and backup are not required for the first version. This is a scope decision, not a permanent prohibition.

## 7. Release verification

Test that deleting one profile removes only that profile's data; complete reset removes all profiles and related progress; notes and examples are removed; derived suggestion inputs and cached summaries are removed; reload does not restore deleted data; and the parent-facing explanation matches actual implementation.

## 8. Open technical decisions

Browser storage technology and quota handling, data protection on shared devices, atomic deletion, schema migration, and any future export/backup capability remain open.
