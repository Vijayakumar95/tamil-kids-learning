# Privacy and Data Decisions

**Status:** Version 0.2 — approved product direction; implementation details and jurisdiction-specific legal review pending before public release.

## 1. Privacy posture

The first version should collect as little information as possible.

A young child should be able to use the experience without creating an account or sharing personal information.

Parent-facing progress information should be useful, limited, descriptive, and consistent with the project's child-first privacy principles.

The platform must not create detailed inferred psychological, behavioural, or ability profiles.

## 2. Product privacy decisions

| Area | Decision | Status |
|---|---|---|
| Account | No account required for first version | Approved direction |
| Advertising | No ads | Product principle |
| Behavioural tracking | No behavioural advertising or cross-site tracking | Product principle |
| Third-party analytics | None in first version unless separately justified and reviewed | Approved direction |
| Progress | Store locally on device where practical | Approved direction; implementation pending |
| Activity interactions | Retain only limited information needed for useful parent-facing progress and agreed activity behaviour | Approved direction; schema pending |
| Parent observations | Allow optional parent-provided observations, distinguishable from system-recorded interactions | Approved direction |
| Parent observation controls | Parents can view, edit, disregard, and delete their observations | Required design |
| Voice recording | Do not record or retain voice | Approved direction |
| Speech transcript | Do not store transcripts | Approved direction |
| Microphone | Off by default; no permission required for touch-only activities | Approved direction |
| Parent controls | Provide clear reset/delete-progress action | Required design |
| Data disclosure | Provide a simple parent-facing explanation of stored information | Required design |
| Cloud sync | Out of scope initially unless a strong need emerges and a separate review is approved | Proposed restriction |

## 3. Data minimisation

Avoid collecting:
- Full name or unnecessary identifying information.
- Exact date of birth.
- Address or precise location.
- Photos or videos of the child.
- Voice recordings or speech transcripts.
- Contact details.
- Advertising identifiers.
- Unnecessary device or usage information.
- Detailed inferred behavioural, psychological, or ability profiles.

Any future feature that appears to need additional personal information requires a written review of:
- Purpose and necessity.
- Whether the same purpose can be achieved with less information.
- What information is collected.
- Who can access it.
- Where it is stored and processed.
- Retention period.
- Editing and deletion behaviour.
- Applicable legal requirements.

## 4. Parent-facing progress information

The platform may retain limited information to provide useful parent-facing descriptions of learning experiences.

Potential information includes:
- Activities explored, revisited, paused, skipped, or stopped.
- Concepts and topics explored.
- Limited records of hints, replay, rephrasing, or demonstrations used.
- Contextual activity choices and interests.
- Concrete activity observations that help parents understand what the child explored.

Parent-provided notes must be distinguished from system-recorded interactions.

This information must not be used to infer or assign:
- Intelligence or aptitude.
- Psychological or personality characteristics.
- Mental-state labels.
- Diagnoses or developmental status.
- Fixed ability levels.
- Comparative performance rankings.

Do not turn activity interactions into an unrestricted behavioural profile.

The exact metadata fields, retention periods, and deletion behaviour must be defined before implementation.

## 5. Local progress and parent controls

If progress is stored locally:
- Explain what is stored and why.
- Keep stored information limited to the approved purpose.
- Provide parent-accessible reset and delete controls.
- Allow parents to edit and delete their own observations.
- Consider shared-device scenarios.
- Ensure deletion behaviour is reliable and testable.

Do not claim that information is stored locally unless the implementation confirms it.

Do not claim that deletion is complete unless the relevant stored information and copies are covered by the implemented deletion behaviour.

## 6. Voice and microphone

Microphone access is not needed for the initial interaction model.

If voice input is considered later:
- Require explicit parent action and permission.
- Explain whether processing happens on-device or remotely.
- Do not retain audio or transcripts by default.
- Provide a touch-only alternative.
- Review the privacy and legal implications before implementation.

## 7. Parent-facing explanation draft

“This learning experience does not require your child to create an account or speak to the device. The first version is designed to work without recording your child's voice.

Limited activity information may be saved so you can understand the activities and concepts your child has explored and the support used during those experiences. Parent-provided notes are separate from activity information.

You will be able to review and manage saved progress using the parent controls. We do not use advertisements or reward systems designed to pressure children to keep playing.”

Update this wording to match the actual implementation before release. In particular, confirm storage location, retained information, access, and deletion behaviour before making specific privacy promises.

## 8. Security and governance questions

Before implementation, decide:
- Which browser or device storage mechanism is used.
- Whether any information leaves the device.
- Whether any network requests are made.
- How shared-device data is protected and deleted.
- What information is accessible to parents.
- How parent observations are edited and deleted.
- What retention periods apply.
- Who can access research and observation notes.
- How dependencies and third-party services are reviewed.
- Which legal obligations apply to the intended platforms and jurisdictions.

## 9. Review gate

No new analytics SDK, account system, microphone workflow, cloud sync, or third-party data service should be added without a written decision explaining its necessity, privacy impact, data handling, and child-facing implications.

No detailed child profile or new category of retained personal information should be introduced without a separate review and project approval.

Review applicable legal requirements before public release. This document records product direction and is not a legal compliance certification.
