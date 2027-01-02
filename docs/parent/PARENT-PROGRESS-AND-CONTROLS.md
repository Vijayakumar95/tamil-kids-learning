# Parent Progress and Controls

**Status:** v0.3 — approved product direction; implementation and data-retention details pending.

Progress is descriptive and contextual. It is not a developmental score, performance rating, or assessment of a child's ability.

## 1. Child profiles

The first version may support multiple child profiles on one device.

Each profile may include:

- A name or nickname to distinguish the child.
- A built-in illustrated avatar.
- The ability to change the avatar later.
- Optional age information. A parent may provide date of birth if they choose.

A full legal name, child photograph, and date of birth must not be required.

Each profile maintains its own activity history, relevant support history, and parent-provided observations.

Profiles are local child-use profiles, not online accounts.

Progress and observations must not be mixed between profiles.

## 2. What parents may see

The parent view may show the following information where useful and appropriate.

### Activities and participation

- Activities and activity families the child has explored.
- Activities the child chooses, revisits, pauses, skips, or stops.
- Whether an activity was explored, completed, paused, or left incomplete.
- Whether an activity was selected by the child or parent where explicitly known.
- Whether the child participated with a hint or parent assistance.

Do not infer independent choice when the selection source is unknown.

### Interests and concepts

- Topics and concepts explored.
- Activities or topics the child appears interested in based on observed choices and participation.
- Topics the child chooses to revisit.
- Optional related activities or offline exploration ideas.

These are contextual observations. They must not be presented as permanent preferences or personality characteristics.

### Observed thinking approaches

Parents may see concrete examples of approaches observed during an activity, such as:

- Sorting objects in more than one way.
- Noticing a change or detail.
- Predicting what might happen next.
- Suggesting more than one possible solution.
- Explaining a choice or action.
- Trying another route or approach.

Describe what happened in the activity rather than assigning a general ability label.

Prefer:

- “Grouped the objects by shape and later tried grouping them by colour.”
- “Suggested two possible ways to help the character.”
- “Replayed the instruction before arranging the sequence.”
- “Explored another route after reaching a blocked path.”

Avoid:

- “Excellent classification ability.”
- “Weak memory.”
- “Advanced reasoning.”
- “Poor attention.”

### Support history

Where useful, parents may see whether the child:

- Replayed an instruction or story.
- Received a small hint.
- Used a simpler example.
- Received a visual clue or demonstration.
- Asked for help or participated with parent support.

This information should help parents understand what support was offered. It must not be used to label the child.

Distinguish between support offered and support actually used where the system can reliably identify the difference.

### Progress over time

Progress may be described through:

- The range of activities and concepts explored.
- Activities and concepts revisited.
- Different approaches observed across experiences.
- Changes in the kinds of support used in particular activities.
- Examples of connections the child made between an activity and everyday experiences.

These observations describe experiences over time. They do not establish mastery, developmental improvement, or a stable level of ability.

## 3. Parent-provided observations

Parents may optionally add notes about:

- What the child said or did during an activity.
- An interest or question noticed outside the platform.
- A real-world experience connected to an activity.
- An idea the parent may want to revisit with the child.
- Support that seemed useful in that particular context.

Parent observations should support optional categories and free-text notes.

Each observation may include its date, context, related activity or topic, parent description, optional reflection, and follow-up idea.

Parent-provided notes must be clearly distinguished from system-recorded interactions.

Parents should be able to:

- View their notes.
- Edit their notes.
- Mark an observation for revisiting.
- Mark it as no longer relevant.
- Disregard a suggested observation.
- Delete individual observations.

Do not infer mental states, personality, intelligence, aptitude, diagnosis, or developmental status from parent notes or activity interactions.

## 4. How observations may influence future activities

Relevant observations may help the platform suggest:

- A familiar activity the child may want to revisit.
- A related concept or activity.
- A different example or variation.
- An activity that uses a support approach previously found useful in a specific context.
- An optional offline activity for parent and child.

Suggestions must remain optional.

Do not create fixed learning paths, permanent child categories, or automatic performance-based progression from these observations.

Do not assume an observed interest is permanent.

Deleting a relevant record or observation must remove its use in future suggestions according to the implemented data model.

## 5. What parents should never see

Do not show:

- IQ, intelligence, aptitude, or brain scores.
- Developmental ratings or diagnostic claims.
- Rankings, percentiles, grades, stars, or comparisons between children.
- Response-time or speed scores.
- Streaks, daily targets, or missed-day warnings.
- Labels such as behind, advanced, weak, gifted, or low ability.
- A single overall score representing the child's learning or thinking.

Do not interpret a skipped activity, request for help, unexpected answer, or unsuccessful attempt as evidence of low ability.

## 6. Parent controls

Parents should be able to:

- Pause and resume an activity.
- Replay or mute narration.
- Simplify an activity where supported.
- Offer a hint or demonstration where supported.
- Skip an activity.
- Finish an activity immediately.
- Return to an activity later.
- View, edit, disregard, and delete parent-provided observations.
- Delete an individual activity record where supported.
- Delete an individual child profile and its associated information.
- Reset or delete all locally stored progress and observations.

A separate parent gate is not required in the initial product direction.

However, parent notes and progress details must not appear in ordinary child activity screens. Parent controls should be separated from the child's main activity interaction.

## 7. Session guidance

Sessions should be short, optional, and responsive to the child's interest and willingness to participate.

- Never pressure a child to continue.
- Do not use completion targets or missed-session warnings.
- Allow the child to pause, skip, or stop.
- End calmly.
- Offer an optional offline activity where useful.

## 8. Example parent summary

> “Today, your child explored a short story and a sorting activity. During the story, they suggested two possible actions for the character. In the sorting activity, they grouped objects by shape. One instruction was replayed. Your child also chose to finish the session early.”

This is an example of descriptive reporting, not an assessment.

## 9. Privacy and data minimisation

Store only information that is necessary for the agreed parent-facing purpose.

- The first-version direction is local-device storage.
- Explain clearly what information is saved and why.
- Distinguish system-recorded interactions from parent-entered notes.
- Keep records separate between child profiles.
- Provide reliable editing and deletion controls.
- Do not store voice recordings or speech transcripts.
- Do not collect precise location or unnecessary identifying information.
- Do not create detailed inferred psychological, behavioural, or ability profiles.
- Do not retain exact activity duration by default.
- Define retention and deletion behaviour before implementation.

Activity records and parent observations should remain until deleted by the parent, the associated profile is deleted, or saved progress is reset.

The final parent-facing explanation must reflect the actual implementation. Do not claim that information is stored locally or deleted unless the implemented behaviour has been verified.
