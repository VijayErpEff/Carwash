# Review rules

## Report format
- Start with the count: "N findings". If none, say "0 findings. No problems found."
- Order by harm. Each finding needs file and line, what breaks, and how to trigger it.
- No file and line, no finding. If unsure, write "To confirm: ...".
- At most 5 nits. Drop the rest.

## What failure looks like here
- A wrong price, phone number, area or claim.
- The form tells the visitor something that did not happen.
- Content hidden when JavaScript is off or motion is reduced.
- Layout breaks or scrolls sideways at phone width.
- Raw hex or one-off colours in a component.
- A broken image URL or missing alt text.

## Skip
- `public/`, `package-lock.json`, `.next/`

## Checks to quote
- Output of the verify skill (`.claude/skills/verify/SKILL.md`). Do not accept "it passes" without output.
