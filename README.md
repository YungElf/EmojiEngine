# ♟️ EmojiEngine

> A chess engine written in God's language — [Emojicode](https://www.emojicode.org/).

[![Language](https://img.shields.io/badge/language-Emojicode-orange?style=flat-square)](https://www.emojicode.org/)
[![Based On](https://img.shields.io/badge/based%20on-ElfEngine-blue?style=flat-square)](https://github.com/YungElf/ElfEngine)

---

## 🧠 What is this?

**EmojiEngine** is a fully functional chess engine implemented in [Emojicode](https://www.emojicode.org/) — an open-source, object-oriented programming language where the syntax is composed entirely of emoji.

It is a port of **[ElfEngine](https://github.com/YungElf/ElfEngine)**, a chess engine originally built in Java. Same logic. Same rules. Different vibes.

---

## 📁 Project Structure

```
EmojiEngine/
└── src/
    ├── main.emojic       # Entry point
    ├── game.emojic       # Game loop and state management
    ├── board.emojic      # Board representation and move application
    ├── piece.emojic      # Piece definitions and movement rules
    └── utils.emojic      # Utility functions
```

---

## 🚀 Getting Started

### Prerequisites

Install the Emojicode compiler. See the [official installation guide](https://www.emojicode.org/docs/guides/install.html).

```bash
# Verify installation
emojicodec --version
```

### Build & Run

```bash
# Compile
emojicodec EmojiEngine/src/main.emojic -o EmojiEngine

# Run
./EmojiEngine
```

---

## ♟️ Features

- Full chess move generation
- Legal move validation
- Board state representation
- Piece logic for all standard piece types — pawns, knights, bishops, rooks, queens, kings
- Written entirely in Emojicode — yes, seriously

---

## 🔗 Related

| Project | Description |
|---|---|
| [ElfEngine](https://github.com/YungElf/ElfEngine) | The original Java chess engine this is ported from |
| [Emojicode](https://www.emojicode.org/) | The language powering this whole thing |

---

## 👤 Author

**YungElf** — [github.com/YungElf](https://github.com/YungElf)
