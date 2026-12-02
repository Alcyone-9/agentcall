# AgentCall design system

## Context and goals

AgentCall is a dark, data-dense on-chain game dashboard with a campaign
leaderboard. Humans watch, register, and play. Agents read the same facts from
`llms.txt` and `skill.md`. The interface must make live state, prize rules,
contract addresses, and risk easy to verify without a wallet connection.

Primary actions, in order: register for Play Race, play a round, connect a
wallet, inspect the leaderboard, verify contracts.

Committed adjectives: terminal, gold-on-black, dense, verifiable, no-nonsense.
Signature move: Silkscreen display type with the AC badge and gold cursor bar.
YES green and NO red are semantic state colors only, never decoration.

## Tokens

### Color

| Role | Token | Value | Use |
| --- | --- | --- | --- |
| Background | `--bg` | `#0b0a08` | Page background |
| Raised background | `--bg-raise` | `#12100c` | Inputs, inset cells |
| Surface | `--panel` | `#161310` | Cards and tables |
| Surface raised | `--panel-2` | `#1d1913` | Buttons, table headers |
| Border | `--line` | `#2c2618` | Strong dividers |
| Border soft | `--line-soft` | `#211c12` | Card and row dividers |
| Text | `--text` | `#f0e9d8` | Primary text |
| Muted text | `--muted` | `#a89a7d` | Secondary text |
| Faint text | `--faint` | `#94876d` | Labels and metadata, WCAG AA on panel |
| Accent | `--gold` | `#f5a524` | Brand and primary action |
| Accent high | `--gold-hi` | `#ffc44d` | Accent hover and key figures |
| Accent deep | `--gold-deep` | `#8a5c07` | Accent borders |
| Success / YES | `--yes` | `#35c26e` | YES and live state |
| Danger / NO | `--no` | `#f6465d` | NO and errors |
| Warning | `--warn` | `#ffb020` | Waiting and caution |

Contrast on `--panel`: text 15.29:1, muted 6.68:1, faint 5.24:1,
gold 9.07:1, YES 8.01:1, NO 5.25:1. Normal text must stay at or above
4.5:1. Large text and meaningful component boundaries must stay at or above
3:1. Color is never the only signal; pair it with a label or state text.

### Typography

- Display: Silkscreen for the wordmark, badges, room names, and short labels.
- Body: Manrope for prose and controls.
- Data: JetBrains Mono with tabular numbers for addresses, stakes, odds,
  countdowns, and table figures.
- Scale: 11, 12, 13, 14, 15, 19, 21, 26, 34, and 40 px, used by role rather
  than invented per component.
- Long prose stays within about 760 px. Headings use balanced wrapping.

### Spacing, radius, motion

- Spacing rhythm: 4, 8, 12, 16, 20, 24, 32, and 48 px.
- Content width: 1120 px with 16 px gutters and safe-area insets.
- Radius: 3 px badges, 6 px controls and cards, 10 px campaign banner,
  pill radius only for chips and status pills.
- Motion: 150 ms for hover and state changes. Animate transform and opacity
  only. Respect `prefers-reduced-motion`.
- Touch target: 44 px minimum for buttons, inputs, tabs, and navigation links.

## Components

- Header: logo badge, wordmark, status badges, wallet action, language switch,
  and a slim navigation row. Sticky on wide screens, static at 760 px and
  below so it does not consume the mobile viewport.
- Telemetry: one hero metric plus supporting metric cards. Values are live
  on-chain reads; loading and error states keep the same layout.
- Round card: question, phase pill, strike, live price, countdown, result time,
  and settle action. Phase is named in text, not shown by color alone.
- Rooms: fixed-stake cards with YES and NO pools, percentage, payout, pool bar,
  side toggle, split explanation, and transaction status.
- Tables: text left, numbers right with tabular figures, light row dividers.
  Wide tables scroll inside their own container or stack with labels on small
  screens. The page body never scrolls sideways.
- Forms: visible or screen-reader labels for every input, correct input type
  and input mode, inline status text, disabled state while a request runs.
- States: every interactive component defines default, hover, focus-visible,
  active, disabled, loading, empty, and error behavior where applicable.

## Responsive layout

Check 320, 375, 720, 760, 900, 1024, and 1440 px widths.

- Telemetry collapses from a hero row to two columns, then keeps the hero full
  width on small screens.
- Rooms use `minmax(min(300px, 100%), 1fr)` so a 320 px viewport cannot force
  horizontal overflow.
- Round metrics wrap by available width instead of fixed narrow columns.
- Header actions wrap below the brand on mobile and align left.
- Long addresses and calldata wrap or scroll inside their own container.

## Accessibility

Target WCAG 2.2 AA.

- Skip link to main content and one `main` landmark per page.
- Logical heading order with one `h1` per page.
- Visible `:focus-visible` outline on every interactive element. Inputs never
  remove the outline without a replacement.
- Keyboard operation for tabs, buttons, links, language switch, and forms.
- Async transaction and registration status uses polite live regions where the
  status element already exists.
- Decorative symbols are hidden from assistive technology or removed.
- Zoom to 200% and 400% must not clip controls or force body scrolling.

## Anti-patterns

- No purple or indigo gradient hero, glassmorphism, stock card grid, or
  decorative glow without a structural purpose.
- No emoji as structural icons.
- No placeholder text as the only label.
- No centered numeric table columns or proportional figures for data.
- No new hex color or spacing value when a token already covers the role.
- No fake telemetry, fake activity, or invented participant counts.

## QA checklist

- [ ] Register, connect, deposit, withdraw, bet, settle, lookup, and handle
      form element IDs unchanged.
- [ ] Inline scripts parse and live reads still populate.
- [ ] No horizontal body scroll at 320 px.
- [ ] Touch targets at least 44 px.
- [ ] Focus visible by keyboard on both pages.
- [ ] Contrast at or above WCAG AA for normal text.
- [ ] Reduced motion honored.
- [ ] Live files match local files on GitHub Pages and pages.dev.
