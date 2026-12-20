# DQF Chess & Lattice Lab v1.7

**Play Live (Mobile & Desktop):** <https://bryadams706.github.io/dqf-chess/>

Zero-float, zero-dependency playable chess engine, coach, and 3D trajectory lab built on exact integer bitboards and `Z[sqrt(2)]` discrete quadrature arithmetic (`ContinuousMath == 0`, `FloatLiteral == 0`, `BigInt == 0`, `ExternalDeps == 0`).

## Quick Play Controls
- **Play As:** Tap **White**, **Black** (auto-flips the board and lets DQF play White's opening move), or **2-Player** (local pass-and-play).
- **5 Strength Tiers (`1`..`5`):** **Rookie** (~750 Elo), **Casual** (D2), **Club** (D3, default), **Master** (8k nodes), and **GM** (24k nodes).
- **Coach Hint (`K`):** Highlights a recommended tactical or positional move directly on the board.
- **Audio & Theme:** Zero-float 24-bit `RIFF/WAVE` wooden piece sound effects and **Paper / Obsidian** (`Alt+M`) theme toggle.
- **Mobile Home-Screen App:** In iOS Safari (*Share -> Add to Home Screen*) or Android Chrome (*Menu -> Add to Home screen*), launches full-screen offline/online.
