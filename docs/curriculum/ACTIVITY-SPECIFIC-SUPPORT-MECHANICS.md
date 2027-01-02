# Activity-Specific Support Mechanics

**Status:** Approved product direction — 2027-01-02
**Stage:** 3 — Adaptive Learning Engine
**Related:** Learning Progression Model; Hint Content Authoring Standard; Parent Observation Data Specification.

## 1. Purpose

Define how the platform supports children when they need help during an activity.

The support framework should encourage independent thinking while making assistance accessible. It must not turn independent thinking into a requirement that causes frustration or prevents a child from receiving help.

Support must be appropriate to the activity family and the child's immediate interaction.

## 2. Common support framework

Use four support levels:

1. Independent thinking and attempts: Give the child an opportunity to understand and engage with the task.
2. Small hint: Offer a gentle clue that directs attention or helps the child reconsider.
3. Larger hint or guided example: Clarify, simplify, highlight relevant information, or guide an intermediate step.
4. Answer reveal or demonstration: Show a possible answer, solution, or process and explain it appropriately.

These levels provide a common framework. They do not require every activity to use identical support content or transitions.

## 3. Initial opportunity and help guardrails

A child should receive a genuine opportunity to engage with an activity before the normal hint sequence begins.

- The help control may be visible but should not dominate the activity.
- If help is requested immediately, gently invite the child to look at or try the task first.
- A meaningful attempt is defined by the activity. It may include selecting an answer, suggesting an idea, moving an object, exploring a route, or making another relevant interaction.
- Once a meaningful attempt has occurred, a small hint may be offered when requested or when the activity's pre-authored support condition is met.
- After a hint, allow an opportunity to respond before progressing to stronger support.
- Do not use a universal attempt count or timer.
- Do not repeatedly require attempts merely to unlock help.
- Parent assistance and accessibility support may be provided at any point.
- If frustration or distress is apparent, offer suitable support or allow the child to pause, skip, or stop without enforcing the normal sequence.

The initial opportunity is intended to encourage thinking, not to prevent help.

## 4. Platform-selected support

The platform determines the next suitable support using pre-authored activity rules.

Relevant context may include:

- Activity family and specific activity.
- Activity variation, where applicable.
- The child's observable interaction.
- Whether a hint was offered or used.
- Whether the child responded after the hint.
- Whether an alternative response method or explanation may be more accessible.

The platform should not infer emotions, intelligence, ability, or understanding from a single interaction.

The child may request help. Parents may intervene at any point. Parent assistance must be distinguishable from system-provided support.

## 5. Activity-family support mechanics

### SA-01 — Listen and Discover

- Small hint: Repeat the instruction slowly.
- Larger hint: Emphasise the important clue, such as a colour, shape, or feature.
- Demonstration: Show an example that matches the instruction.
- Use visual clues alongside narration where useful.
- Accept reasonable alternatives when the clues permit more than one interpretation.

### SA-02 — Story Detective

- Small hint: Invite the child to notice something in the story or picture.
- Larger hint: Highlight a relevant story detail or ask a simpler related question.
- Demonstration: Offer one possible interpretation and explain it.
- Accept different plausible interpretations rather than steering every response towards a predetermined answer.
- Support touch-based choices and open-ended responses through pointing, arranging, drawing, or parent-mediated conversation.
- Speech recognition is not required in the initial version.

### SA-03 — Remember and Arrange

- Small hint: Repeat the sequence or invite the child to recall what happened first.
- Larger hint: Reduce the number of items or reveal one correct position.
- Demonstration: Show the complete sequence and explain it.
- Reducing task complexity is permitted where appropriate.
- Do not use speed as a measure of recall.

### SA-04 — Find the Connection

- Small hint: Invite the child to notice a shared feature.
- Larger hint: Suggest a possible property such as shape, colour, category, or purpose.
- Demonstration: Show one possible grouping and invite the child to discover another.
- Accept multiple valid groupings and relationships.
- Do not treat one possible classification rule as the only correct answer.

### SA-05 — Little Explorer Maze

- Small hint: Highlight the destination or invite the child to look ahead.
- Larger hint: Highlight a possible next direction or a small section of the route.
- Demonstration: Show one possible route.
- Allow exploration and different routes without penalties.
- Offer support after repeated unsuccessful exploration or when requested.
- Do not use lives, timers, penalties, or failure loops.

### SA-06 — What Would You Do?

- Small hint: Invite the child to consider how another person might feel.
- Larger hint: Give a familiar everyday example.
- Demonstration: Describe one possible safe and helpful action.
- Accept different safe and reasonable responses.
- Do not present one moral response as the only correct answer.
- Include appropriate safety guidance where necessary.

### SA-07 — Wonder & Discover

- Small hint: Replay relevant narration or highlight a visual detail.
- Larger hint: Explain the concept using a simpler example or visual sequence.
- Demonstration: Show the process through an animation or real-world example.
- Support is optional learning assistance, not a compulsory question-and-answer progression.
- A child may simply listen, observe, replay, pause, or finish the experience.

## 6. Answer reveal

Answer reveal is the final level in the normal support sequence.

Where appropriate, it should:

- Show a possible answer, solution, or process.
- Explain it in simple, age-appropriate language.
- Avoid presenting one answer as the only valid response in open-ended activities.
- Allow the child to continue exploring after the explanation.

The platform may provide a demonstration immediately when appropriate, including when explicitly requested, when accessibility requires it, or when the activity is designed as a concept-learning experience.

A revealed answer is a learning opportunity, not a failure.

## 7. Repeated difficulty

If the child continues to experience difficulty after a larger hint:

- Offer a suitable demonstration or answer explanation where appropriate.
- Avoid repeating the same prompt indefinitely.
- Allow another example, a break, another activity, pause, skip, or stop.
- Do not automatically downgrade difficulty.
- Do not interpret difficulty as a diagnosis or fixed ability.

## 8. Previous support context

Limited information about support used in an activity may inform future suggestions.

For example, a visual clue used during a maze may be considered when the child revisits a similar activity.

Such information must remain contextual and revisable. The platform must not assume that the child always needs the same support.

## 9. Response methods and accessibility

The initial interaction model should support touch-based responses and optional natural spoken responses.

- Touch is the reliable default for digital interactions.
- Open-ended activities may allow pointing, selecting, arranging, drawing, or explaining.
- Children may speak naturally to a parent.
- Speech recognition is not required for the initial version.
- Do not require microphone access, voice recording, or speech transcripts.
- Parent assistance must remain available.

## 10. Design restrictions

Do not introduce:

- Universal attempt thresholds or timers.
- Punishment for requesting help.
- Repeated identical prompts.
- Forced answer explanations.
- Automatic difficulty increases based on one correct response.
- A single expected answer for genuinely open-ended activities.
- Performance scores or ability labels based on support use.

## 11. Implementation boundary

The common framework and family-level support intentions are approved.

The following remain to be specified:

- Activity-specific support triggers and exact transition conditions.
- Reusable hint content and metadata.
- Exact interaction-event fields.
- Parent-observation fields and retention implementation.
- Accessibility exceptions and their activity-specific handling.

This document records product direction. It does not mean every activity's actual hint content or support trigger has been authored and approved.
