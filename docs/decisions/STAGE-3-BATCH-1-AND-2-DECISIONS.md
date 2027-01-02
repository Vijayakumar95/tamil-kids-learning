# Stage 3 — Batch 1 and Batch 2 Decisions

**Status:** Approved product direction
**Approval date:** 2027-01-02
**Repository baseline:** `b50f9757861bac7cc09651be62ac9f95dfe25391`

## 1. Support mechanics

The project owner approved the recommendations for Q1–Q6.

- A meaningful attempt is activity-specific. It may be selecting, pointing, identifying, grouping, matching, suggesting an idea, exploring a route, observing, listening, replaying, or another relevant interaction.
- A genuine initial opportunity to engage is provided. A small hint may be offered when requested or when an activity-specific pre-authored condition is met after a meaningful attempt.
- After a hint, allow an appropriate opportunity to respond. If further help is useful, provide a different or stronger form of support rather than repeating the same hint.
- No universal attempt count or timer is used.
- Answer reveal or demonstration is the final level in the normal support sequence and is not enabled initially in the normal path.
- Earlier demonstration is permitted when appropriate for concept learning, accessibility, or an explicit child request.
- If a child asks for the answer, gently invite an initial look or attempt without creating a barrier. If the child continues to request it, provide suitable support or demonstration.
- If frustration or distress is apparent, bypass the normal sequence and offer help, a simpler example, demonstration, parent assistance, pause, skip, or stop.

For SA-07 — Wonder & Discover, listening and observation can be meaningful participation; a spoken answer is not required.

## 2. Platform

The first release is a **responsive web application with mobile-screen support**. PWA packaging, native Android, iOS, desktop packaging, and cross-device sync are deferred for later evaluation.

This decision does not select a framework, backend, hosting provider, database, or browser support matrix.

## 3. Minimum progress record

Use a two-part progress model.

### 3.1 Structured activity history

Record, where applicable:

- Activity started, completed, paused, skipped, stopped, and revisited.
- Activity identity, family, and relevant concepts.
- Support offered and used, where known.
- Parent assistance only when explicitly identified.
- Observable interaction approaches only when actually captured.

Do not infer emotion, ability, understanding, motivation, or independent choice from events that do not establish them. Exact duration is not required by default. Do not collect voice recordings or speech transcripts.

### 3.2 Selected learning examples

Retain actual responses or concise interaction descriptions only for selected activities where they provide meaningful parent-facing value. Each activity must justify what is retained and why. Do not retain every answer by default or keep open-ended response histories indefinitely.

This preserves useful examples of learning while avoiding unnecessary detailed tracking.

## 4. Parent observations

Approved optional categories:

- Interest or curiosity.
- Something the child noticed.
- A question the child asked.
- A problem-solving approach.
- A real-world connection.
- Something to revisit.
- Other.

Parent notes are separate from system-recorded events. Parents can edit, disregard, and delete notes.

## 5. Reset and backup

Complete reset removes all local child profiles, activity records, selected learning examples, parent observations, and saved information used for future suggestions, including derived summaries and cached data. Export and backup are not required in the first version.

## 6. Boundaries

Progress is descriptive, not an assessment. Activity-to-dimension mappings describe design intentions; they do not prove that a child demonstrated or mastered a dimension. Do not create intelligence scores, developmental ratings, fixed ability labels, rankings, streaks, or comparisons.

## 7. Related existing documents

- `docs/curriculum/ACTIVITY-SPECIFIC-SUPPORT-MECHANICS.md`
- `docs/curriculum/HINT-CONTENT-AUTHORING-STANDARD.md`
- `docs/curriculum/PARENT-OBSERVATION-DATA-SPECIFICATION.md`
- `docs/curriculum/DATA-RETENTION-AND-CHILD-PROFILES.md`
- `docs/parent/PARENT-PROGRESS-AND-CONTROLS.md`
