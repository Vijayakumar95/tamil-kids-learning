# Data Retention and Child Profiles

**Status:** Approved product direction — 2027-01-02
**Stage:** 3 — Adaptive Learning Engine
**Related:** Privacy and Data Decisions; Parent Observation Data Specification; Parent Progress and Controls.

## 1. Purpose

Define the first-version direction for child profiles, local progress storage, data retention, and parent deletion controls.

The platform should maintain separate learning histories for children who use the same device while collecting as little information as possible.

This document records product direction. It does not specify or certify a completed technical storage implementation.

## 2. Child profiles

The first version may support multiple child profiles on one device.

Each profile maintains its own:

- Activity history.
- Concepts explored.
- Relevant support history.
- Parent-provided observations.
- Contextual interests and optional future activity suggestions.

Information from one profile must not be mixed into another child's progress history.

Profiles are local child-use profiles, not online accounts.

## 3. Profile information

### 3.1 Display name

A parent provides a name or nickname to distinguish the profile.

A full legal name must not be required.

### 3.2 Avatar

The profile uses a selectable built-in illustrated avatar.

- The avatar can be changed later.
- A child photograph is not required.
- Do not require uploading a photograph.

### 3.3 Age information

Age information is optional.

A parent may provide date of birth if they choose to. It must not be mandatory for profile creation.

If age-appropriate activity suggestions later require age information, use only what is necessary for that purpose.

Do not use age information to generate developmental ratings, ability comparisons, or fixed learning labels.

The exact age-data representation and retention behaviour remain technical decisions.

## 4. Storage direction

The first-version direction is local-device storage.

- Store approved profile information and limited progress information on the device.
- Do not require an account.
- Do not introduce cloud sync in the initial version.
- Do not introduce third-party analytics by default.
- Do not transmit child progress to external services without a separate review and project approval.

After the complete product is ready for testing, the project may research free storage or sync options. Any such option requires a separate review of privacy, security, access, cost, retention, and deletion implications.

Local-first is a product direction, not a claim that a particular storage technology has already been selected or verified.

## 5. Information to retain

Subject to activity-specific justification, the platform may retain:

- Profile display name or nickname.
- Selected avatar.
- Optional age information supplied by the parent.
- Activity participation events.
- Activities and concepts explored.
- Limited support-event metadata.
- Selected activity responses only where justified.
- Parent-provided observations.

Do not retain by default:

- Exact activity duration.
- Voice recordings.
- Speech transcripts.
- Precise location.
- Child photographs or videos.
- Unnecessary identifying information.
- Detailed inferred psychological, behavioural, or ability profiles.

## 6. Retention

### 6.1 Activity records

Retain limited activity records until the parent deletes an individual record, deletes the associated profile, or resets saved progress.

Do not automatically treat older activity records as current interests.

### 6.2 Parent observations

Retain parent observations until the parent deletes them or deletes the associated profile or all saved progress.

Parents may edit, disregard, or mark observations as no longer relevant.

### 6.3 Contextual suggestions

Information used for future activity suggestions must be limited to approved profile data and observations.

Deleting the relevant activity record or observation must also remove its use in future suggestions, subject to the implemented data model.

A complete reset must clear saved information used for future suggestions.

## 7. Deletion controls

Parents should be able to:

1. Delete an individual activity record where supported.
2. Delete an individual parent observation.
3. Delete an individual child profile and its associated data.
4. Reset all saved progress and parent observations on the device.

The complete-reset action must also clear information used to generate future activity suggestions.

Deletion behaviour must cover relevant stored copies and derived data. It must be testable before the platform makes a complete-deletion promise.

## 8. Parent access and shared-device considerations

A separate parent gate is not required in the initial product direction.

However:

- Parent notes and progress details must not appear in ordinary child activity screens.
- Parent controls should be presented separately from the child's main activity interaction.
- Profile selection should make it clear which child is using the experience.
- Switching profiles must not mix activity history or observations.
- Profile deletion and complete reset must be deliberate actions with clear consequences.

The technical design must consider accidental profile switching and accidental deletion, without adding unnecessary barriers to ordinary child use.

## 9. Research observations

Project research observations are separate from runtime profile and activity data.

- Keep research records anonymised.
- Do not automatically export runtime activity data into research documents.
- Do not include original child photographs or recordings.
- Add new child-specific research observations only with explicit project-owner approval.
- Keep research access limited to authorised collaborators.
- Record the source and limitations of observations.
- Do not treat one child's observations as broad developmental validation.

## 10. Implementation and verification requirements

Before implementation, define:

- Storage technology and data boundaries.
- Profile and event schemas.
- How profile data is separated.
- Whether any information leaves the device.
- How deletion covers records and derived suggestion data.
- How local data is protected on a shared device.
- How backup, export, or sync would work if considered later.
- How data reset and profile deletion will be tested.

Do not claim local-only storage, secure isolation, or complete deletion until the implemented behaviour has been verified.

## 11. Review gate

Any proposal to add mandatory age information, accounts, cloud storage, external analytics, voice processing, or additional child data requires a separate written decision and privacy review.

This document records product direction and is not a legal compliance certification.
