# Privacy and Data Decisions

**Status:** Version 0.1 — proposed baseline. Review legal requirements for intended jurisdictions and platforms before public release.

## 1. Privacy posture

The first version should collect as little information as possible. A young child should be able to use the experience without creating an account or sharing personal information.

## 2. Proposed decisions

| Area | Proposed decision | Status |
|---|---|---|
| Account | No account required for first version | Proposed |
| Advertising | No ads | Product principle |
| Behavioural tracking | No behavioural advertising or cross-site tracking | Product principle |
| Third-party analytics | None in first version unless separately justified and reviewed | Proposed |
| Progress | Store locally on device where practical | Proposed |
| Voice recording | Do not record or retain voice | Proposed |
| Speech transcript | Do not store transcripts | Proposed |
| Microphone | Off by default; no permission for touch-only activities | Proposed |
| Parent controls | Clear reset/delete-progress action | Required design |
| Data disclosure | Simple parent-facing explanation | Required design |
| Cloud sync | Out of scope initially unless a strong need emerges | Proposed |

## 3. Data minimisation

Avoid collecting full name, exact date of birth, address or precise location, photos/videos, voice recordings, transcripts, contact details, advertising identifiers, or detailed behavioural profiles.

Any future feature that appears to need these requires a written review of purpose, necessity, retention, access, deletion, and legal basis.

## 4. Local progress

If progress is stored locally, explain what is stored and why; limit it to activity state and parent-useful preferences; provide reset/delete; avoid sensitive labels or inferred ability profiles; consider shared-device scenarios.

## 5. Voice

Microphone is not needed for the initial interaction model. If voice input is considered later, require explicit parent action and permission, explain on-device vs remote processing, do not retain audio/transcripts by default, provide touch-only alternative, and assess applicable law.

## 6. Parent-facing explanation draft

“This learning game does not need your child to create an account or speak to the device. The first version is designed to work without recording your child's voice. Any saved progress stays on this device where possible. You can clear saved progress using the parent controls. We do not use ads or reward systems that encourage children to keep playing.”

Update this wording to match actual implementation before release.

## 7. Security and governance questions

Decide which browser storage is used, whether any network requests occur, how dependencies are reviewed, how shared-device data is deleted, what legal obligations apply, who can access research notes, and retention periods.

## 8. Review gate

No new analytics SDK, account, microphone workflow, cloud sync, or third-party service should be added without a written decision explaining necessity, privacy impact, and child-facing implications.
