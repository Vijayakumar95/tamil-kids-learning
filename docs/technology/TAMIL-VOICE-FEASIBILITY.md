# Tamil Voice Feasibility Plan

**Status:** Version 0.1 — test plan, not a technology selection.

## 1. Product direction

Use spoken Tamil prompts as a helpful option, but keep answers touch-based in the first version. Do not make young-child speech recognition a dependency.

Narration should be replayable, pausable, short, and supported by visual cues. A child must be able to use the activity with sound muted and microphone permission denied.

## 2. Options to evaluate

### Device/browser text-to-speech
Potential advantages: no need to pre-record every prompt; dynamic generation; may avoid external processing depending on platform.

Risks: Tamil voice availability differs by device, OS, browser, and installed voices; pronunciation/prosody vary; same prompt may sound different; voice selection may be inconsistent.

### Human-recorded narration
Potential advantages: natural pronunciation, consistent voice identity and pacing, careful review of child-friendly phrasing.

Risks: recording/editing effort, asset size, and dialect/voice selection need deliberate approval.

### Hybrid
Use human recordings for core instructions/stories and consider TTS for dynamic text only after testing. No option is selected yet.

## 3. Test environments

Test actual target Android devices, desktop Chrome/Edge, desktop Firefox/Safari where relevant, and iOS Safari only if in scope.

## 4. Acceptance criteria

Tamil is understandable and reasonably natural on target devices; replay/pause work; narration does not overlap child interaction; muted/touch-only use remains possible; microphone permission is not required; data flow is understood; parent can disable narration.
