# Parent Observation and Learning Progress Data Specification

**Status:** Approved product direction — 2027-01-02
**Stage:** 3 — Adaptive Learning Engine
**Related:** Parent Progress and Controls; Privacy and Data Decisions; Data Retention and Child Profiles.

## 1. Purpose

Provide parents with useful information about the activities, concepts, and experiences their child explores.

The platform should record limited, observable interactions and allow parents to contribute their own observations.

The system must distinguish between:

- System-recorded interaction events.
- Parent-provided observations.

These sources must never be presented as interchangeable.

The purpose is to support understanding and future learning suggestions, not to assess, rank, or label a child.

## 2. System-recorded activity information

### 2.1 Activity participation

Record the following events where applicable:

- Activity started.
- Activity completed.
- Activity paused.
- Activity skipped.
- Activity stopped.
- Activity revisited.

Record whether an activity was selected by the child or parent only where this is explicitly known.

Do not infer independent choice when the selection source is unknown.

Do not retain exact activity duration by default.

### 2.2 Topics and concepts explored

Record:

- Activity identity and family.
- Relevant learning dimensions invited by the activity.
- Subject or concept explored.
- Related concepts encountered.
- Whether an activity or concept was revisited.

Learning-dimension mappings describe the activity's design intention. They do not establish that the child demonstrated or mastered a dimension.

### 2.3 Observable interaction approaches

Where the activity supports and captures them, record observable approaches such as:

- Sorting and grouping.
- Predicting.
- Comparing.
- Recalling.
- Sequencing.
- Exploring alternative approaches.
- Explaining or communicating an idea.

Only record an approach when supported by an actual interaction or explicit observation.

Do not infer an unobserved thinking process from a selected answer.

### 2.4 Child responses

Retain actual responses only in selected activities where they provide meaningful parent-facing value.

Response retention must:

- Be activity-specific and justified.
- Avoid unnecessary detailed response histories.
- Avoid retaining voice recordings or speech transcripts.
- Avoid converting responses into ability or psychological labels.

Where retaining the actual response is unnecessary, record a limited interaction description instead.

## 3. Support information

Record relevant support events:

- Instruction replayed.
- Small hint offered or used.
- Larger hint offered or used.
- Visual clue used.
- Simpler example provided.
- Demonstration or answer explanation shown.
- Parent assistance recorded, where explicitly identified.

Where possible, distinguish between a support being offered and a support actually being used.

Parents may see contextual summaries of support used during activities.

Example:

> "During the maze activity, a visual clue was shown before the child continued exploring."

Do not claim that a support method caused improvement unless that conclusion is independently justified. A sequence of events is not proof of causation.

## 4. Parent-provided observations

Parents may optionally record observations from activities and experiences outside the platform.

### 4.1 Suggested fields

| Field | Description |
| --- | --- |
| Observation ID | Unique identifier |
| Profile ID | Child profile to which the note belongs |
| Observation date | Date the observation occurred |
| Entry date | Date the parent recorded it |
| Context | During an activity or outside the platform |
| Related activity/topic | Optional activity or concept reference |
| Category | Optional organisational category |
| What the parent noticed | Free-text observation |
| Child's words or actions | Optional description |
| Parent reflection | Optional parent interpretation |
| Follow-up idea | Optional activity or experience to revisit |
| Review status | Current, revisit, no longer relevant, or disregarded |

### 4.2 Parent controls

Parents should be able to:

- Add observations.
- View observations.
- Edit observations.
- Mark observations for revisiting.
- Mark observations as no longer relevant.
- Disregard observations.
- Delete individual observations.

Parent notes must remain distinguishable from system-recorded interactions.

The platform must not infer intelligence, personality, mental states, diagnosis, or developmental status from parent notes.

## 5. Future activity suggestions

Limited observations may help the platform suggest:

- A familiar activity to revisit.
- A related topic or concept.
- Another activity within a relevant family.
- An activity variation.
- A support method previously used in a particular context.
- An optional offline parent-child experience.

Suggestions must remain optional.

Observed interests must be contextual and revisable.

For example, record that animal-related activities were explored or revisited recently rather than assigning a permanent label such as "the child likes animals".

Do not create fixed learning paths or permanent child categories from observations.

Do not automatically increase difficulty based on recorded interactions.

## 6. Parent progress dashboard

The parent-facing experience may include:

- Activities and concepts explored.
- Activities revisited.
- Observable interaction approaches recorded.
- Support offered and used.
- Parent-provided observations.
- Related concepts that could be explored next.
- Participation across experiences over time.

### 6.1 Experience timeline

A chronological timeline may describe experiences.

Example:

- Monday: Story Detective — explored possible solutions.
- Tuesday: Wonder & Discover — explored plant growth.
- Thursday: Little Explorer Maze — explored different routes.

The timeline is descriptive, not a performance record.

Do not include:

- Daily targets.
- Streaks.
- Missed-session warnings.
- Response-speed scores.
- Completion percentages used as performance ratings.
- Comparisons with other children.

## 7. Privacy and data separation

System-recorded interactions and parent-entered observations must be logically separated in the data model and clearly distinguished in the parent interface.

Collect only the minimum information necessary for the approved parent-facing purpose.

Do not create:

- Detailed inferred behavioural profiles.
- Psychological or personality profiles.
- Intelligence or aptitude scores.
- Developmental ratings.
- Permanent ability labels.
- Comparative rankings.

Do not retain voice recordings or speech transcripts.

Exact response data should be retained only when justified by a specific activity and parent-facing purpose.

## 8. Deletion and retention requirements

Parents must be able to:

- Delete an individual parent observation.
- Delete an individual activity record where supported.
- Reset or delete all locally stored progress.

Retention periods, storage mechanisms, deletion dependencies, and any copies must be defined before implementation.

Deletion must be testable. Do not claim complete deletion unless all relevant stored copies are covered by the implemented behaviour.

## 9. Implementation boundary

This document approves the product direction and proposed information categories.

The following still require technical specification:

- Exact event schema and field types.
- Activity-specific response-retention decisions.
- Parent-observation storage structure.
- Retention periods and deletion implementation.
- Rules for using observations in future suggestions.
- Local storage and security architecture.

No implementation should collect additional child information merely because a field could be useful in the future.
