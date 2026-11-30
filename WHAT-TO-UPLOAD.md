# What to upload

Copy-only update. One file.

| File | Goes to |
| --- | --- |
| `index.html` | repo root (replace the existing one) |

No image or video changes — the `assets/` folder stays exactly as it is.

## What changed

Structure change plus copy edits.

1. **Process, step 4 (Credentials people already hold)** — new closing paragraph:
   UAT flagged the gap before release, it was ticketed, and it shipped as a known
   gap because making email mandatory for policyholders meant a phone-to-email
   migration that was not ready.

2. **Research findings moved into Process** as step 6, before the results section.
   It now reads as the step that informed the change rather than as an outcome.
   Its copy also notes that the account creation stress point matched what UAT had
   already flagged.

3. **Findings renamed to Outcome** in the section heading, the desktop nav and the
   mobile stepper.

4. **Outcome, Reflection** — reworded. The research ran after launch rather than
   before it, but it still changed the design: the findings showed the account
   creation page was not needed as a step of its own, so the step was removed and
   email made mandatory for everyone, new and existing users.

5. **Carousel layout fix** — slides no longer stretch to the height of the tallest
   map, so each caption sits on its own image instead of floating a few hundred
   pixels below it. The frame now resizes to the slide on screen, and the active
   slide is detected by centre position rather than by how much of it is visible
   (a tall map could never cover enough of a short frame to register).

6. **Mobile menu button** — now sits on a rounded-square scrim (62% black, blurred)
   with light bars, instead of bare dark bars with a drop shadow. It stays readable
   wherever it lands as the page scrolls over cards.
