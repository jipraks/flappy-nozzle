# ⛽ Flappy Nozzle

A Flappy Bird-style mini game with a gas station twist — instead of a bird, you fly a **fuel nozzle**, and instead of pipes, you dodge **fuel dispensers** (the pump machines at gas stations, complete with animated digital liter counters).

**Play it here:** https://jipraks.github.io/flappy-nozzle/

## 🤖 Built with Claude Code in a single prompt

This entire game was created by **[Claude Code](https://claude.com/claude-code)** (model **Fable 5**) from **one single prompt** — no follow-up instructions, no manual edits. Claude wrote the code, ran it in a browser, played the game to verify scoring/collision/game-over behavior, and fixed visual issues on its own, all within the same prompt.

## ✨ Features

- **Single HTML file** — no build step, no external assets, no dependencies. All graphics are drawn with Canvas 2D and all sound effects are synthesized with the Web Audio API.
- **Animated fuel dispensers** as obstacles, with live digital counters (liters & price) on glowing green screens.
- **Expressive character** — the nozzle blinks, its eye follows the direction of movement, its hose sways with physics, and it sprays fuel droplets on every flap.
- **Parallax background** — sunset sky, drifting clouds, a city skyline with lit windows, swaying palm trees, and a scrolling asphalt road.
- **Juicy effects** — screen shake, hit flash, spark explosions, dust puffs, floating "+1" popups.
- **Progression** — the gap between dispensers shrinks as your score grows, best score is saved in `localStorage`, and you earn medals (bronze 5+, silver 10+, gold 20+, platinum 30+).
- **Works everywhere** — click, tap, or press Space/↑/W. Responsive scaling for both mobile and desktop.

## 🎮 How to play

Tap / click / press <kbd>Space</kbd> to flap. Fly the nozzle through the gaps between the fuel dispensers. Hit one (or the ground) and your tank runs empty!

## 🚀 Run locally

Just open `index.html` in a browser. That's it.
