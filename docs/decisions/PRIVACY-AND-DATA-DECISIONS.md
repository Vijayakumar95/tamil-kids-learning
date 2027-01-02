# Privacy and Data Decisions

**Status:** Version 0.3 — approved product direction; implementation details and jurisdiction-specific legal review pending before public release.

## 1. Privacy posture

The first version should collect as little information as possible.

A young child should be able to use the experience without creating an online account or sharing information with an external service.

The product may maintain local child profiles so multiple children can use the same device with separate learning histories.

Parent-facing progress information should be useful, limited, descriptive, and consistent with the project's child-first privacy principles.

The platform must not create detailed inferred psychological, behavioural, or ability profiles.

## 2. Product privacy decisions

| Area | Decision | Status |
| --- | --- | --- |
| Online account | No account required for first version | Approved direction |
| Child profiles | Multiple local profiles may be supported | Approved direction; implementation pending |
| Profile display name | Name or nickname used to distinguish profiles; full legal name not required | Approved direction |
| Profile avatar | Built-in illustrated avatar; changeable later | Approved direction |
| Age information | Optional; parent may provide date of birth if they choose | Approved direction; exact representation pending |
| Advertising | No ads | Product principle |
| Behavioural tracking | No behavioural advertising or cross-site tracking | Product principle |
| Third-party analytics | None in first version unless separately justified and reviewed | Approved direction |
| Progress storage | Local-device storage first | Approved direction; implementation pending |
| Activity interactions | Retain only limited information needed for agreed parent-facing purposes | Approved direction; schema pending |
| Parent observations | Optional and distinguishable from system-recorded interactions | Approved direction |
| Parent observation controls | Parents can view, edit, disregard, and delete their observations | Required design |
| Voice recording | Do not record or retain voice | Approved direction |
| Speech transcript | Do not store transcripts | Approved direction |
| Microphone | Off by default; no permission required for touch-only activities | Approved direction |
| Parent gate | No separate parent gate required in initial product direction | Approved direction; shared-device design pending |
| Parent controls | Provide clear individual deletion and complete reset actions | Required design |
| Data disclosure | Provide a simple parent-facing explanation of stored information | Required design |
| Cloud sync | Not part of initial version; research possible after the product is ready and tested | Deferred |

## 3. Data minimisation

Avoid collecting:

- Full legal names or unnecessary identifying information.
- Mandatory exact date of birth.
- Address or precise location.
- Photos or videos of the child.
- Voice recordings or speech transcripts.
- Contact details.
- Advertising identifiers.
- Unnecessary device or usage information.
- Detailed inferred behavioural, psychological, or ability profiles.

A parent may optionally provide date of birth as profile age information. It must not be mandatory for profile creation.

Any future feature that appears to need additional personal information requires a written review of:

- Purpose and necessity.
- Whether the same purpose can be achieved with less information.
- What information is collected.
- Who can access it.
- Where it is stored and processed.
- Retention period.
- Editing and deletion behaviour.
- Applicable legal requirements.

## 4. Child profiles

The first version may support multiple child profiles on one device.

Each profile may contain:

- A name or nickname.
- A built-in illustrated avatar that can be changed.
- Optional age information, including parent-provided date of birth if chosen.
- Its own activity history.
- Its own limited support history.
- Its own parent observations.

Profiles are local child-use profiles, not online accounts.

Do not require a full legal name, child photograph, or mandatory date of birth.

Do not use age information to create developmental ratings, ability comparisons, or permanent child labels.

Progress and observations must remain separated between profiles.

## 5. Parent-facing progress information

The platform may retain limited information to provide useful parent-facing descriptions of learning experiences.

Potential information includes:

- Activities explored, revisited, paused, skipped, or stopped.
- Whether an activity was selected by the child or parent where explicitly known.
- Concepts and topics explored.
- Limited records of hints, replay, rephrasing, or demonstrations used.
- Observable interaction approaches captured by an activity.
- Contextual activity choices and interests.
- Selected activity responses only where justified.
- Parent-provided observations.

Parent-provided notes must be distinguished from system-recorded interactions.

This information must not be used to infer or assign:

- Intelligence or aptitude.
- Psychological or personality characteristics.
- Mental-state labels.
- Diagnoses or developmental status.
- Fixed ability levels.
- Comparative performance rankings.

Do not turn activity interactions into an unrestricted behavioural profile.

Do not retain exact activity duration by default.

## 6. Local progress, retention, and parent controls

The first-version product direction is local-device storage.

- Store only approved profile and progress information needed for the agreed purposes.
- Do not require an online account.
- Do not introduce cloud sync in the initial version.
- Keep parent observations separate from system-recorded interactions.
- Provide parent-accessible individual deletion and complete reset controls.
- Allow parents to edit and delete their own observations.
- Consider shared-device scenarios and profile separation.
- Ensure deletion behaviour is reliable and testable.

Activity records should remain until deleted by the parent, the associated profile is deleted, or saved progress is reset.

Parent observations should remain until deleted by the parent, the associated profile is deleted, or saved progress is reset.

A complete reset must also clear saved information used for future activity suggestions.

The project may research free storage or sync options after the product is ready and tested. Any external storage proposal requires a separate privacy, security, access, cost, retention, and deletion review.

Do not claim that information is stored locally unless the implementation confirms it.

Do not claim that deletion is complete unless the relevant stored information and copies are covered by implemented deletion behaviour.

## 7. Voice and microphone

Microphone access is not needed for the initial interaction model.

If voice input is considered later:

- Require explicit parent action and permission.
- Explain whether processing happens on-device or remotely.
- Do not retain audio or transcripts by default.
- Provide a touch-only alternative.
- Review the privacy and legal implications before implementation.

Children may speak naturally to a parent during open-ended activities. The platform does not need to record or transcribe that speech.

## 8. Parent-facing explanation draft

> “This learning experience does not require your child to create an online account or speak to the device. You can create separate child profiles on the device using a name or nickname and an illustrated avatar. Providing age information is optional.
>
> Limited activity information may be saved on the device so you can understand the activities and concepts your child has explored and the support used during those experiences. Parent-provided notes are separate from activity information.
>
> You can review and manage saved progress and observations using the parent controls. We do not use advertisements or reward systems designed to pressure children to keep playing.”

Update this wording to match the actual implementation before release. In particular, confirm storage location, retained information, profile separation, access, and deletion behaviour before making specific privacy promises.

## 9. Security and governance questions

Before implementation, decide:

- Which browser or device storage mechanism is used.
- How child profiles and their records are separated.
- Whether any information leaves the device.
- Whether any network requests are made.
- How shared-device data is protected and deleted.
- What information is accessible to parents.
- How parent observations are edited and deleted.
- What retention periods apply.
- How deletion covers information used for future suggestions.
- Who can access research and observation notes.
- How dependencies and third-party services are reviewed.
- Which legal obligations apply to the intended platforms and jurisdictions.

## 10. Review gate

No new analytics SDK, online account system, microphone workflow, cloud sync, or third-party data service should be added without a written decision explaining its necessity, privacy impact, data handling, and child-facing implications.

No detailed child profile or new category of retained personal information should be introduced without a separate review and project approval.

Review applicable legal requirements before public release. This document records product direction and is not a legal compliance certification.
