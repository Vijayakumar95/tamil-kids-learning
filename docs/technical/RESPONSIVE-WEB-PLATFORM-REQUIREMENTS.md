# Responsive Web Platform Requirements

**Status:** Approved product direction; technical implementation deferred
**Stage:** 3 — Adaptive Learning Engine
**Approval date:** 2027-01-02

## 1. Initial target

The first release is a responsive web application designed for mobile screens and usable on larger screens.

Requirements:

- Mobile layouts are a first-class experience.
- Touch is the reliable default interaction method.
- Tamil text must remain readable, with suitable font rendering and wrapping.
- Use clear, large touch targets and low-clutter screens.
- Essential controls must not depend on hover.
- Support portrait and landscape where the activity allows.
- Provide calm navigation and predictable pause, replay, simplify, skip, and stop controls where applicable.
- Do not require installation, microphone access, or speech recognition.

## 2. Browser and device baseline

A supported browser/device baseline must be defined during technical design and verified through practical testing. Do not claim support for every browser or device before testing. Optional browser capabilities need graceful fallbacks.

## 3. Deferred decisions

The following are deferred:

- Installable PWA and offline caching.
- Native Android and iOS applications.
- Desktop application packaging.
- Cross-device synchronisation.
- Cloud account and sign-in model.

## 4. Architecture direction

Keep activity content, interaction rules, and presentation sufficiently separated to allow future platform options to reuse approved learning content. This does not mandate a particular framework or architecture.

The local progress design must satisfy the companion retention and reset requirements. The storage technology is not selected here.

## 5. Acceptance considerations

Before implementation approval, define and test viewport support, Tamil readability, touch target sizing, keyboard and screen-reader access for parent controls, audio playback and fallback behaviour, orientation changes, interrupted sessions, local data handling, and complete reset.

## 6. Non-goals

This document does not select a frontend framework, backend language, hosting platform, database, analytics provider, or application-store strategy. It does not authorise implementation.
