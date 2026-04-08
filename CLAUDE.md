# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Language

This project is written in [Emojicode](https://www.emojicode.org/) — an object-oriented language where identifiers, keywords, and control flow are expressed as emoji. Source files use the `.emojic` extension.

Key syntax:
- `🐇 Name Super? 🍇 … 🍉` — class definition
- `🖐 name Type` — instance variable
- `🆕 params 🍇 … 🍉` — initializer; `🐖 field val` sets a field inside it
- `❗️ emoji params ➡️ RetType 🍇 … 🍉` — method; `🐕 emoji args❗️` = self-call
- `🍊 cond 🍇 … 🍉 🍋 🍇 … 🍉` — if / else
- `🔁 cond 🍇 … 🍉` — while; `🔂 item list 🍇 … 🍉` — for-each
- `🍦 x val` / `🍮 x val` / `🔀 x val` — let / var / reassign
- `↩️ val` — return; `😀 str❗️` — print
- `🔤…🔤` — string literal; `🍪 a b c 🍪` — concatenation
- `🍨🍡T🍆` list: `🆕 🍨🍡T🍆 ❗️` create, `l 🐻 v❗️` append, `l 🐽 i❗️` get (→ optional), `l 🐷 i v❗️` set, `l 🐔❗️` count
- `🍭T` optional; `🍺 expr` force-unwrap; `🤷` nil; `🍊🍦 x opt 🍇 … 🍉` if-let
- Arithmetic: `➕ ➖ ✖️ ➗`; comparison: `🙌 ❎ ◀️ ▶️`; logic: `👐 💢 🚫`; booleans: `👍 👎`

## Build & Run

```bash
# Compile (run from EmojiEngine/)
emojicodec src/main.emojic

# Run
./main
```

Install Emojicode: https://www.emojicode.org/docs/guides/installation.html

## Architecture

### File overview

| File | Contents |
|---|---|
| `board.emojic` | `♻️` (Move) + `📋` (Board) — the entire engine core |
| `game.emojic` | `🎮` (Game) — AI and CLI game loop |
| `piece.emojic` | Documentation of piece encoding (no code) |
| `utils.emojic` | Documentation of coordinate layout (no code) |
| `main.emojic` | `🏁` entry point |

### Piece encoding (integers stored in the 64-element `sq` list)
- `0` = empty
- `1–6` = white Pawn/Knight/Bishop/Rook/Queen/King
- `9–14` = black (same types + 8)
- Type regardless of colour: `p mod 8` (e.g. `12 mod 8 = 4` = rook)

### Coordinate system
```
rank 8 → indices  0– 7   (a8=0, h8=7)
rank 7 → indices  8–15
…
rank 1 → indices 56–63   (a1=56, e1=60, h1=63)
```
White pieces move toward lower indices (direction = −8); black toward higher (+8).

### Board class (`📋`) key methods
| Method | Purpose |
|---|---|
| `🎲` | Generate all pseudo-legal moves for the side to move |
| `⚖️` | Return only legal moves (filters out moves leaving own king in check) |
| `⚡️ move` | Make a move (mutates board, pushes onto history stack) |
| `⏪` | Undo the last move (pops history stack) |
| `👁` | Is the current side's king in check? |
| `🚨 sq byWhite` | Is square `sq` attacked by the given colour? |
| `📊` | Static evaluation (positive = white ahead, centipawns) |
| `🖥` | Print ASCII board to stdout |

### Move flags (`♻️` field `flag`)
`0`=normal, `1`=pawn double push, `2`=en passant, `3`=castle kingside, `4`=castle queenside, `5–8`=promote to Q/R/B/N

### AI (`🎮`)
NegaMax with alpha-beta pruning. Default depth = 4 (configurable in `main.emojic`). Entry point: `🧠` returns the best `🍭♻️`. Internally calls `🤖 depth alpha beta`.

### I/O (requires wiring up)
In `game.emojic` → method `🏃🏃` there is a placeholder `🔤e2e4🔤` where stdin reading must be inserted. In Emojicode, reading a line typically looks like `🍦 raw 👂🏼 🎶❗️` (exact API depends on installed version — check the `files` or `io` package docs).

Move input format: `"e2e4"` (from-square + to-square). Promotion: `"e7e8q"`.
