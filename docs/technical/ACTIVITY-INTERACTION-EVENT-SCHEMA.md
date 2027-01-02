# Activity Interaction Event Schema

**Status:** Proposed technical specification for review
**Stage:** 3 — Adaptive Learning Engine

## 1. Purpose and principles

Define a minimal event model for activity continuity and descriptive parent-facing progress.

- Record only events with an approved purpose.
- Prefer explicit facts over inferences.
- Keep system events separate from parent observations.
- Do not record exact duration by default.
- Do not store voice recordings or speech transcripts.
- Do not infer emotion, intelligence, ability, mastery, or motivation.
- Do not turn event counts into scores, rankings, streaks, or comparisons.

## 2. Event envelope

| Field | Required | Description |
| --- | --- | --- |
| `event_id` | Yes | Unique event identifier |
| `profile_id` | Yes | Local child-profile identifier |
| `event_type` | Yes | Controlled event name |
| `occurred_at` | Yes | Event timestamp |
| `activity_id` | Conditional | Activity identity |
| `activity_version` | Conditional | Content version, where available |
| `activity_family_id` | Conditional | Activity family |
| `concept_ids` | No | Explicitly associated concepts |
| `source` | No | Explicitly known selection source |
| `support_level` | No | Support level for a support event |
| `support_type` | No | Hint, replay, visual clue, simpler example, demonstration, or parent help |
| `interaction_approach` | No | Observable approach actually captured |
| `response_reference` | No | Reference to an approved retained learning example |
| `metadata_version` | Yes | Schema version |

Conditional fields are required only for event types where they apply.

## 3. Controlled event types

- `activity_started`
- `activity_completed`
- `activity_paused`
- `activity_skipped`
- `activity_stopped`
- `activity_revisited`
- `support_offered`
- `support_used`
- `parent_assistance_recorded`
- `selected_response_retained`

Do not collect an event merely because it is technically easy to collect.

## 4. Event rules

### Participation

Record activity and concept context where applicable. Record whether the child or parent selected an activity only when explicitly known. Do not infer independent choice. A skipped or stopped activity is incomplete, not failed.

### Support

Distinguish support offered from support used where possible. Support use is not evidence of low ability.

### Observable approaches

Examples include sorting, grouping, predicting, comparing, recalling, sequencing, exploring another route, and explaining an idea. Record only when actually captured. Do not infer a thinking process from a selected option.

### Selected responses

Actual response content is not a default event field. Retain a response only under an activity-specific decision that establishes meaningful parent-facing value. A concise description may be sufficient. Do not retain every answer by default.

## 5. Parent-facing summaries

Summaries may describe activities and concepts explored, revisits, support options used, selected learning examples, and parent notes clearly labelled as parent-provided.

Do not claim that an activity mapping proves mastery. Do not generate grades, ability scores, rankings, percentiles, streaks, or developmental ratings.

## 6. Validation and deletion

Validate controlled event types, required fields, timestamps, profile/activity references, support fields, and schema version. Events must be removed with the relevant profile or complete reset. Derived summaries and suggestion inputs must also be removed.

## 7. Open implementation decisions

Timestamp format and timezone handling, storage technology, identifier generation, schema migration, and the exact event list for each activity remain technical design decisions.
