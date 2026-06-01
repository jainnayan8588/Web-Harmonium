# QA Checklist

Use this checklist before publishing or sharing the app.

## Basic load

- [ ] Page opens without a blank screen.
- [ ] Header and keyboard are visible.
- [ ] Creator attribution is visible.
- [ ] FTUE guide appears for a fresh browser/localStorage state.
- [ ] Guide button replays the FTUE.
- [ ] Reset Guide clears the guide-seen state.

## Audio initialization

- [ ] Initialize Instrument works.
- [ ] If sample loading fails, fallback sound still works.
- [ ] All Off stops all notes.
- [ ] Tab blur/page hide stops stuck notes.

## Keyboard

- [ ] Mouse click plays notes.
- [ ] Touch/pointer play works on mobile/tablet.
- [ ] Laptop keyboard mapping works.
- [ ] Multiple keys pressed quickly do not miss notes often.
- [ ] 24/36/48 key range switching works.
- [ ] Center Sa works.

## Voices

- [ ] Harmonium plays.
- [ ] Piano plays and releases correctly.
- [ ] Grand Piano plays and releases correctly.
- [ ] Layered voice plays without excessive clipping.
- [ ] Switching voices stops old/stuck notes.

## Composition player

- [ ] Play works.
- [ ] Stop works.
- [ ] Pause/Resume works.
- [ ] Count-in works.
- [ ] Slow Practice works.
- [ ] Loop selected line works.
- [ ] Save as Song works.

## Raga and drone

- [ ] Raga selection changes highlights.
- [ ] Scale lock works.
- [ ] Drone starts/stops.
- [ ] Drone follows transpose reasonably.

## Views and tools

- [ ] Essentials view is concise.
- [ ] Studio Tools shows advanced tools.
- [ ] Performance Mode works.
- [ ] Diagnostics Run Test passes.
- [ ] Copy Test Report works.

## Mobile

- [ ] Layout is readable on phone.
- [ ] Keyboard is usable in landscape.
- [ ] Sticky/top controls are usable.
- [ ] Touching keys does not cause disruptive scrolling.
