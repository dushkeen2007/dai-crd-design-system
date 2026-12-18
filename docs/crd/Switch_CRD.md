---
id: switch
name: Switch
version: 0.2.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/9HJKnsULzjyRTOm21yKHbI/DAI-CRD-Design-System?node-id=2017-212
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-17
---

# CRD: Switch

---

# 1 · Requirements

## Purpose

Turns one setting on or off, and the change takes effect right away with no Save button. The
switch only shows a new value once the change has really happened.

## Scope

**In scope:**

- One on/off setting, with or without a visible label
- Changes that take a moment to save, and changes with nothing to wait for
- Settings lists, tables, and switches beside other controls

**Out of scope:**

- A choice that waits for a submit: Checkbox
- One choice from a set: Radio
- Description and help text: Field

## Anatomy

- **Track**: the pill the thumb sits in
- **Thumb**: the circle that slides along the track
- **Tick**: the mark inside the thumb when on
- **Spinner**: the busy mark inside the thumb while a change saves
- **Label**: the text that names the setting. Optional

## Functional requirements

* F1: A switch is either on or off.
* F2: Activating a switch asks for the opposite value.
* F3: The value changes only once the consumer confirms that the change went through.
* F4: If the change fails, the switch keeps its old value.
* F5: The label sits before or after the track.
* F6: The label sits before the track by default.
* F7: When the label sits before the track, the switch fills its container's width, with the track
  at the end.
* F8: When the label sits after the track, the space between them stays the same at any container
  width.
* F9: A long label wraps. It never truncates.
* F10: When the label wraps, the track aligns with its first line.
* F11: The person can't change a disabled switch's value.

## States

* S1: Every state exists for both on and off.
* S2: Default: at rest.
* S3: Hover: the pointer is over the label or the track.
* S4: Pressed: the pointer is held down on the label or the track.
* S5: Focus: the switch has keyboard focus.
* S6: Disabled (F11).
* S7: Loading: a requested change has neither been confirmed nor failed within 400ms.
* S8: In loading, the spinner shows inside the thumb, in place of the tick.
* S9: In loading, the thumb stays at the old value's position.
* S10: Once loading starts, it lasts at least 500ms, even if the change is confirmed or fails
  sooner.
* S11: Loading can combine with focus.
* S12: Loading never combines with hover, pressed or disabled.

## Behaviour

* B1: Clicking the label or the track activates the switch.
* B2: Clicking the space between the label and the track does nothing.
* B3: From activation until the change is confirmed or fails, and for as long as loading lasts,
  activating the switch again does nothing.
* B4: A change confirmed before loading starts (S7) flips the switch without showing the spinner.
* B5: On a value change, the thumb slides across while the track colour and the tick fade in or
  out.
* B6: Under reduced motion, a value change jumps straight to the end state.
* B7: Under reduced motion, the spinner is a still icon.
* B8: The thumb never follows the pointer.
* B9: Pressing and releasing on the label or the track counts as a click, however far the pointer
  moved in between.

## Content

* C1: The text announced in loading is "Saving".
* C2: The text announced when a change fails is "Couldn't save. [Label] is still [on or off]. Try
  again.", with the accessible name as [Label].

## Accessibility

* A1: The switch has `role="switch"`, so its value is announced as on or off.
* A2: The exposed value changes only when the visible value does (F3).
* A3: On entering loading, the switch announces C1 politely, from a live region it always renders.
* A4: When the change is confirmed, the new value is announced through `role="switch"`, not the
  live region.
* A5: When the change fails, the switch announces C2 politely from the same live region, even if
  loading never showed.
* A6: Focus stays on the switch through loading, success and failure.
* A7: The tick and the spinner are decorative and hidden from assistive technology.
* A8: A disabled switch can't receive focus.

## Integration

**Composition rules:**

* I1: [review] Wherever a change can fail, the consumer shows a failure message, such as a toast
  or inline text.

**Children:** none. The tick is the check icon; the spinner is a spinner icon.

**Used in:** settings lists, tables

## Ruled out

- Use in forms with a submit: people couldn't tell whether flipping it had already done something.
- A fixed label side: see Design decisions, F5.
- A description as a Switch part: Field owns it.
- No label part at all: every team would have to add and connect its own.
- Visible On/Off text: takes room, needs translating, and can be mistaken for the label.
- Position and colour as the only cues: hard to read on a lone switch.
- A second size: no evidenced need yet, and the tick may not stay readable.
- Flipping before the save is confirmed: flipping back after a failure is easy to miss.
- A spinner beside the track: needs reserved space, or the row jumps.
- Dimming while saving: looks the same as disabled.
- Showing the spinner on every change: it would flicker on fast saves.
- An error state: the switch is still correct after a failure, so a message explains it (I1).
- Cancelling a change mid-save: it may already have gone through.
- A read-only state: too easily confused with disabled.
- The space between label and track as a click target: see Design decisions, B2.
- Truncating the label: hides part of what the setting does.
- Dragging the thumb: a click or a key press already does the job.
- Cancelling a click because the pointer moved: harder for people with shaky hands.
- Hover and pressed looks in loading: they hint that a click would work.
- Leaving the failure announcement to the consumer: see Design decisions, A5.
- A separate Spinner component: the thumb only needs an icon.
- New colour tokens for the tick and the spinner: the track's tokens already do the job.
- Keeping a disabled switch focusable: adds Tab stops that do nothing.
- A label that changes with the value: people couldn't tell whether it names the current value or
  what a click would do.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Closest precedent: the [Checkbox CRD](https://github.com/masofon/pluto-ds/blob/main/docs/crd/Checkbox_CRD.md),
which lives in another repo.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | off | off, on | |
| state | Variant | default | default, hover, pressed, focus, disabled | Only disabled is a code prop; the rest are interaction states |
| loading | Variant | false | false, true | Only with default and focus (S11, S12) |
| label side | Variant | before | before, after | |
| Show label | Boolean | true | | When off, code still needs an accessible name |
| Label | Text | Switch label | | |

## Design decisions

* 2026-12-17: F3: the switch shows on only when it's really on, because for high-stakes settings
  like payments people need to know it worked.
* 2026-12-17: F5: settings lists want the track at the end; wide pages and rows beside checkboxes
  want the label close. Overrules the Checkbox CRD's single label side.
* 2026-12-17: F6: settings lists are the Switch's main job.
* 2026-12-17: B2: a stray click would change a live setting, and the space stays free for a link.
  Overrules the Checkbox CRD's B1.
* 2026-12-17: I1 is a requirement, not advice: without a message, a failed change leaves people
  guessing.
* 2026-12-17: The tick is a third cue, after position and colour, and echoes Checkbox.
* 2026-12-17: Colours come from the Component-tier set shared with Checkbox and Radio (token
  conventions § Which tier, step 2).
* 2026-12-17: The shared set gains ink tokens for unchecked controls, one per state, to colour an
  off switch's thumb without tying it to the border.
* 2026-12-17: The tick and the spinner use the track's background tokens, so they look cut out of
  the thumb and share its contrast. Those tokens' scopes widen to strokes, because icons are strokes.
* 2026-12-17: S10: without it, a save that ends just after the delay flashes the spinner. The new
  value can show slightly late.
* 2026-12-17: An off switch's thumb is a quiet grey, so off looks calmer than on.
* 2026-12-17: Loading is its own property, like error on Checkbox, so it can combine with focus (S11).
* 2026-12-17: The track is shorter than the concept, to fit the existing size scale.
* 2026-12-17: S7, S10: the timings are starting points, to tune after testing. They sit here because
  Figma can't show them.
* 2026-12-17: A5: a failure is never silent: the switch says how its own saving ended, with one
  standard line.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

- Turning a single setting on or off, when it takes effect right away
- A settings list, or a table column of on/off settings

**When not to use:**

- The change waits for a Save or Submit button: use Checkbox
- People pick one of several options: use Radio

**Patterns:**

- Settings list: keep the default label side, so the switches line up (F7).
- Wide page, or beside checkboxes and radios: put the label after the switch (F8).

**Content:**

- In a table with the label off, the accessible name says which setting and which row.
- Name the setting, not the action: "Wi-Fi", not "Turn on Wi-Fi". The label has to make sense both
  on and off, and inside the failure text (C2).

## Gotchas

- Keyboard users skip a disabled switch (A8), so write the reason it's locked nearby.
- The switch announces that a save failed (A5), so use your own message (I1) for the cause and the
  next step. If you announce it too, don't repeat the switch's line.
- A change with nothing to wait for, like dark mode, should confirm straight away, or the switch
  never moves (F3).

---
