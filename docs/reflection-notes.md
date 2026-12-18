# Reflection notes

A running log for the Brief 02 reflection. One entry for every interview question where I didn't take Claude's recommendation.

| # | Date | Step | Question | Claude recommended | I chose | My reasoning |
|---|---|---|---|---|---|---|
| 1 | 2026-12-17 | CRD interview: anatomy | Where does the label sit? | Always before the switch, with the switch at the end of the row | Let the designer choose: before or after | Layout depends on context: settings lists want the switch at the end, but on wide pages or next to checkboxes and radios, the label should sit close and line up. |
| 2 | 2026-12-17 | CRD interview: states | What happens while a change is saving? | Flip straight away and save quietly in the background | Wait, then flip: show it's loading, and only move once the change goes through | The switch should only show on once it's really on, since flipping back after a failed save is easy to miss, and for high-stakes settings like payments people need to know it worked. |
| 3 | 2026-12-17 | CRD interview: states | What happens if the save fails? | Keep the old value, no error state, and leave the message to the product | Took it, but made it stricter: the CRD requires a failure message, such as a toast or inline text | Not asked for separately. The rule covers the catch in the recommendation: a team that forgets the message leaves people guessing. |
| 4 | 2026-12-17 | CRD interview: behaviour | What can people click to flip it? | The label, the switch and the gap between them, same as Checkbox | The label and the switch, not the gap | Leaving the gap out avoids accidental changes, since a switch acts instantly, and keeps that space free for other things like a link. |
| 5 | 2026-12-17 | CRD review: accessibility | Who announces what while saving and after a failure? | The switch announces "Saving"; the consumer's failure message must be announced as well as shown | The switch announces failure too | A failure is never silent: the switch says how its own saving ended, with one standard line. |
| 6 | 2026-12-17 | CRD review: content | What should the failure line say? | "Couldn't save" | "Couldn't save. [Label] is still [on or off]. Try again." | No reason given. |

## How AI was used

- 2026-12-17, concept: I was under the weather, so I used Figma AI to create the toggle instead of sketching it myself first. It shows the switch on in light mode and off in dark mode. The tick, spinner, states and label come from the CRD.
