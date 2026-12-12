# The Dev Decides

**You can be right and still lose.**

A mobile-first 2D rage platformer. Survive endless, far longer, wicked levels, then face the dev at the exit gate. He asks the questions, he marks the answers, and he makes the rules. Correct answers can be stamped wrong. Wrong answers can be accepted. Argue, flatter, or bribe him, if that page even appears.

Built by [Obadasa Kayode Benjamin](https://github.com/Expert-dev-source), founder of Lordic, the company behind [Widgetflow, lead capture widgets for websites](https://widgetflow.co).

## Play

Open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

The game is a single self-contained HTML file with art inlined. No build step, no dependencies to install.

## Controls

- Touch: left, right, JUMP x2 (tap again mid-air for double jump), RST
- Keyboard: arrows or A/D to move, Space/W/Up to jump and double jump, R to reset, Esc/P to pause
- Inverted controls and sound toggles on the home screen

## How it works

- Questions only at the exit gate, never during platforming.
- Each question rolls separately to trigger, on all levels: Q1 85%, Q2 35%, Q3 8%, Q4 6.5%, Q5 5%, Q6 3.5%, Q7 2%. The chain stops at the first failed roll. If Q1 does not trigger, the dev just decides.
- The Argue / Flatter / Bribe page appears on only 10% of gates.
- Right answers can be marked wrong, depending on his mood: Generous 5%, Petty 15%, Unhinged 25%.
- Gate rejection sends you back to the start of the level. Three rejections in a row and he is forced to accept.
- Trap deaths respawn at checkpoints.

## The wickedness

- Endless levels, far longer and stronger as you climb, milestones every 5 levels
- Random climb towers, drop shafts, and split high/low routes, rolled fresh every run
- Portals that transport you across the level, including a gold SHORTCUT? troll portal that sends you back
- Rotating terrain: Neon Void, Lava Forge, Ice Circuit, Toxic Jungle, Glitch Core
- Blind zones with a small flickering light around you
- Hidden pop-up spikes, invisible blocks, bait coins, fake checkpoints, a runaway fake gate, collapsing floors, gravity and reversed-control zones, lying signs
- Banana peels that slip and shove you forward, and a falling keyboard key that slams you flat
- 68 gate questions, 36 rejection excuses with a collection book, dev moods, Appeal

## Feedback

The in-game feedback widget is powered by [Widgetflow, lead capture widgets for websites](https://widgetflow.co). Rate the game honestly. The dev is watching.

## Security notes

Static client-side game: restrictive Content Security Policy, frozen config, tamper detection on coins/level/score, no secrets in code. A browser game cannot be made fully unhackable on the player's own device; a future online leaderboard will validate scores on a server.
