# Waypoint shell — mock design record

Date: 2026-11-30

## Premise

"Constrained todo" is read as a commitment ledger with hard limits: a fixed
number of slots, one open loop per destination, and a dated checkpoint on every
promise. The shell does not hold an open list. It holds destinations and
checkpoints, then derives one next action when the holder is stuck.

The product is a database shell layer: a command surface over records, with an
inspector that shows the derived action and the reasoning chain behind it.
Suggestions are fixtures here; the intended engine is trained on mental
frameworks and past decisions.

## Target and split

Web app, light theme as the base, desktop 1440 with a narrow 390 layout.

- 60% work — promise table and shell transcript
- 30% controls — next action, reason chain, framework, horizon, energy, take
- 10% state — top strip counts and bottom status line

## Visual decisions

- Monochrome alpha ladder on white. No tinted grays, no decorative accent.
- State is carried by shape plus label: filled square active, hollow square
  blocked, soft square held. Hue never does the work alone.
- Inter for the interface; one monospace family confined to the shell region.
  The second family is an encoding of the shell, not decoration — this is the
  one deliberate departure from a single-family system.
- 11/12/14px chrome scale, 24–30px rows, 8px gutters, 1px hairlines, 4px radii.
- Sentence case throughout. No emoji, no uppercase chrome, no shadows.
- Selection uses a 9% wash plus a left ink marker; peers render identically.

## Operable surface

- Rail views: promises, destinations, checkpoints, frameworks, log.
- Filters: all, active, blocked, held.
- Row selection updates the suggestion inspector.
- Shell commands: `help`, `next`, `show <view>`, `hold <id>`, `frame <name>`,
  `clear`. Unknown input prints an honest error line.
- Horizon and energy segments show the value they hold.
- Take it clears a blocked or held promise and writes the action to the log.

## Deliberately absent

- No real inference model, persistence, sync, or auth. Records are fixtures.
- No dark variant yet; light is the proof surface.
- No framework editor — frameworks are read-only in this mock.

## Verification

- `shot.png` — 1440x813, rendered in headless Chrome from the real file.
- `shot-mobile.png` — 390x1220, rendered through a 390px iframe because
  headless Chrome enforces a 500px minimum window width.
- Command probe in headless Chrome returned: help lines=10, `next` trace
  present, `show destinations` switched view, `hold p02` set state to Held,
  unknown command produced the error line, `clear` emptied output, `Take it`
  logged `taken p02 — Lay clothes · Now · Mid`.
