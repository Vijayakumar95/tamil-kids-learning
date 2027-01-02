# Parent Observation and Learning Example Schema

**Status:** Proposed technical specification for review
**Stage:** 3 — Adaptive Learning Engine

## 1. Purpose

Keep parent-authored observations separate from selected learning examples captured during activities. Neither is a child assessment.

## 2. Parent observation record

| Field | Required | Description |
| --- | --- | --- |
| `observation_id` | Yes | Unique identifier |
| `profile_id` | Yes | Local child-profile identifier |
| `observed_at` | Yes | Date of observation |
| `category` | Yes | Approved category |
| `note_text` | Yes | Parent-authored note |
| `created_at` | Yes | Creation timestamp |
| `updated_at` | Yes | Last edit timestamp |
| `status` | Yes | Active or disregarded |
| `schema_version` | Yes | Schema version |

Approved categories:

- `interest_or_curiosity`
- `something_child_noticed`
- `question_child_asked`
- `problem_solving_approach`
- `real_world_connection`
- `something_to_revisit`
- `other`

Notes are optional, editable, and deletable. Parents may disregard a note without turning it into a negative record about the child.

## 3. Selected learning example

Retain an example only when an activity-specific decision establishes meaningful parent-facing value.

| Field | Required | Description |
| --- | --- | --- |
| `example_id` | Yes | Unique identifier |
| `profile_id` | Yes | Local child-profile identifier |
| `activity_id` | Yes | Source activity |
| `activity_version` | No | Activity content version |
| `concept_ids` | No | Explicitly associated concepts |
| `captured_at` | Yes | Capture timestamp |
| `example_type` | Yes | Response or concise interaction description |
| `content` | Yes | Minimal retained content |
| `retention_reason` | Yes | Activity-specific parent-facing purpose |
| `schema_version` | Yes | Schema version |

The exact response fields and retention reason must be defined per activity. Do not retain every response merely because it can be captured.

## 4. Provenance and separation

- Label parent notes as parent-provided.
- Identify the activity context for system-captured examples.
- Do not rewrite a parent note as a system conclusion.
- Do not present an example as proof of mastery or stable ability.
- Do not infer personality, mental state, intelligence, diagnosis, or developmental status.

## 5. Future suggestions

A note or example may inform an optional future suggestion only when relevant. Use must be contextual and revisable. A single observation must not create a permanent preference, fixed pathway, or ability label.

Parents can disregard or delete notes. Complete reset removes observations, examples, and information derived from them for future suggestions.

## 6. Parent-facing view

May show activities and concepts explored, revisits, support options used, selected examples with context, and parent notes clearly separated from system-recorded information.

Avoid grades, percentages, intelligence or aptitude scores, developmental ratings, rankings, streaks, response-time scores, and comparisons.

## 7. Open implementation decisions

Note length and validation, activity-specific response formats, optional tags, retention rules for each selected example, and invalidation of derived suggestions after editing or deletion remain to be defined.
