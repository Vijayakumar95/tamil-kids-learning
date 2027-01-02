# Hint Content Authoring Standard

**Status:** Approved product direction — 2027-01-02
**Stage:** 3 — Adaptive Learning Engine
**Related:** Activity-Specific Support Mechanics; Calm Interaction Standard; Tamil Language and Narration Guide.

## 1. Purpose

Define a reusable, structured approach for authoring hints, guidance, narration, visual clues, and demonstrations across activity families.

All child-facing learning and interaction content must be prepared, reviewed, and approved before a child starts an activity.

The initial platform must not depend on live AI generation to create activity instructions, hints, answers, or explanations during a child's session.

## 2. Language and communication

All child-facing language should be:

- Conversational and natural.
- Age-appropriate.
- Clear and easy to understand.
- Consistent with children's everyday language environment.
- Encouraging without excessive praise or pressure.

### 2.1 Tamil-first approach

Tamil is the primary language.

Natural colloquial Tamil and Tamil-English code-mixing are permitted where they make communication clearer and more familiar.

Examples:

- "இதுல என்ன வித்தியாசம் தெரியுது?"
- "இன்னொரு தடவை நல்லா பாரு."
- "இந்த இரண்டு shapes-ல என்ன ஒத்துப் போகுது?"
- "வேற ஒரு வழியில try பண்ணலாமா?"

Avoid:

- Unnecessarily formal or textbook-style Tamil.
- Forced translations of familiar English words.
- Complicated vocabulary unsuitable for young children.
- Unnatural or inconsistent code-mixing.
- Instructions that are longer than necessary.

Final wording should be reviewed by a Tamil-speaking parent or educator familiar with children's everyday speech.

## 3. Hint content requirements

Each authored hint should have:

1. Tamil text.
2. Narration text where spoken guidance is appropriate.
3. Optional visual instruction or visual reference.
4. A clearly defined support level.
5. A specific learning or interaction purpose.
6. A condition describing when the hint is appropriate.
7. A suitable follow-up interaction.

Not every hint needs a visual element. Not every activity requires narration at every support level.

## 4. Hint purposes

Each hint should have one or more defined purposes.

| Purpose | Description |
| --- | --- |
| Direct attention | Help the child notice a relevant object, clue, or detail |
| Recall | Invite the child to remember something previously seen or heard |
| Clarify | Make the instruction or question easier to understand |
| Simplify | Reduce task complexity without changing its central purpose |
| Connect | Help the child relate two objects, ideas, or experiences |
| Encourage another approach | Invite the child to explore a different possibility |
| Guide a process | Demonstrate or describe an intermediate step |
| Demonstrate | Show a possible answer, solution, or concept |

Avoid hints that simply repeat the original question without adding useful guidance.

## 5. Multiple hints

Where appropriate, provide more than one hint at the same support level.

This helps prevent repetitive wording and allows the platform to select a suitable alternative.

Alternative hints must:

- Serve the same intended support purpose.
- Avoid introducing contradictory instructions.
- Remain suitable for the activity and variation.
- Preserve the activity's central learning intention.

The platform selects from approved alternatives rather than inventing new hints during a session.

## 6. Structured hint representation

Each hint should be documented with the following fields:

| Field | Purpose |
| --- | --- |
| Hint ID | Unique identifier |
| Activity ID | Activity to which the hint belongs |
| Activity variation | Easier, Core, or Exploratory, where applicable |
| Support level | Small hint, larger hint, or demonstration |
| Hint purpose | Attention, recall, clarification, simplification, etc. |
| Trigger condition | When the hint may be offered |
| Tamil text | Text displayed to the child |
| Narration text | Spoken version, where applicable |
| Visual reference | Approved image, animation, or visual instruction |
| Expected child interaction | What the child can do next |
| Alternative hint IDs | Other approved hints at the same level |
| Review status | Draft, under review, approved, or rejected |
| Reviewer notes | Language, factual, or interaction feedback |

## 7. Review and approval

Child-facing content must be reviewed before release.

Review should cover:

- Natural conversational Tamil.
- Appropriate Tamil-English mixing.
- Age-appropriate vocabulary.
- Clarity and length.
- Whether the hint genuinely helps.
- Whether it accidentally reveals the answer too early.
- Whether multiple valid answers are respected.
- Whether narration matches displayed text.
- Whether visual instructions match the intended interaction.
- Whether the hint maintains the Calm Interaction Standard.

The project owner may perform the review or use a specialised Tamil-language review agent.

Review feedback and final approved content should be retained in the activity documentation.

## 8. Pre-authored content principle

The initial platform should use pre-authored and reviewed content during sessions.

The following must be defined before an activity is released:

- Activity instructions.
- Prompts and questions.
- Expected responses.
- Alternative valid responses where relevant.
- Hint content and support sequence.
- Narration.
- Visual guidance.
- Demonstrations and answer explanations.
- Completion, pause, skip, and stop behaviour.
- Relevant parent guidance.

No live AI-generated child-facing instructions, hints, answers, or explanations are required in the initial version.

## 9. Content completeness and release gate

An activity must not be considered implementation-ready merely because its main question or screen is complete.

Its required prompts, response handling, support content, narration, visual references, and interaction transitions must be documented and reviewed.

A support type may be marked not applicable where it is genuinely unnecessary for that activity. Record the reason.

## 10. Future implementation boundary

The structured content model should allow future activities to reuse approved hint patterns without forcing identical wording or interaction mechanics across activity families.

The content architecture must support localisation and review without requiring live content generation.
