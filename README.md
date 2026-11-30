<div align="center">

# 2048

A Java implementation of the sliding-tile puzzle game 2048

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JUnit](https://img.shields.io/badge/tests-JUnit%204-25A162)
![Course](https://img.shields.io/badge/UC%20Berkeley-CS%2061B-003262)

<img src="docs/images/gameplay.gif" alt="2048 gameplay animation" width="304">

</div>

## Overview

Project 0 for UC Berkeley's CS 61B (Data Structures). The course staff provided the GUI,
input handling and board representation; I implemented the game logic in
[`Model.java`](src/game2048/Model.java): tilting the board in any direction, merging tiles,
keeping score, and detecting when the game is over.

## Features

- **Tilt in four directions** with one piece of logic. `Board.setViewingPerspective(side)`
  rotates the coordinate system, so `tilt()` only handles the "move north" case.
- **Correct 2048 merge rules**: two equal adjacent tiles merge into one tile of double the
  value; a merged tile does not merge again on the same move; with three equal tiles in a
  row, the leading two merge.
- **Scoring**: each merge adds the new tile's value to the score; the max score is
  updated when a game ends.
- **Game-over detection**: the game ends when a 2048 tile exists, or when there is no empty
  square and no two adjacent tiles share a value.
- **88 JUnit tests** (provided by course staff) covering constructors, empty-space and
  max-tile checks, move detection, and tilts in every direction. All pass.

## Demo

The animation above and the board below were rendered from the real `Game`, `Model`
and `BoardWidget` classes, driven by a scripted key sequence (down, left, down, right,
up, ...) with a seeded random tile generator.

<p align="center"><img src="docs/images/board.png" alt="Final board, game over" width="360"></p>

## How It Works

`Model.tilt(side)`:

1. Sets the board's viewing perspective to `side`, so the move is always treated as "up".
2. Walks each column from the top row down, counting empty squares and tiles seen so far,
   and uses `Board.move` to slide each tile up past the empty squares, merging it with the
   tile above when both have the same value (and adding the merged value to the score).
3. Resets the perspective to `NORTH`, re-checks game-over, and notifies observers
   (the GUI) only if the board changed.

The GUI follows the observer pattern: `GUI` observes `Model` and asks `BoardWidget` to
animate tiles sliding to their new positions.

## Project Structure

```
.
├── src/game2048/
│   ├── Model.java         # game state and tilt/merge/game-over logic (my implementation)
│   ├── Board.java         # 2-D tile grid with a rotatable viewing perspective
│   ├── Tile.java          # a single tile (value + position)
│   ├── Side.java          # NORTH/EAST/SOUTH/WEST with coordinate transforms
│   ├── Game.java          # game loop: reads keys, tilts the model, adds random tiles
│   ├── GUI.java           # window, menu and score label (uses ucb.gui2)
│   ├── BoardWidget.java   # draws and animates the board (uses ucb.gui2)
│   ├── GUISource.java     # keyboard input + random tile generator
│   ├── InputSource.java   # input-source interface
│   ├── BoardLogger.java   # writes board states to a log
│   └── Main.java          # entry point (--seed, --log options)
├── tests/game2048/        # JUnit tests for Model (provided by course staff)
├── docs/images/           # README images
└── archive/               # original course skeleton README and config
```

## Getting Started

Prerequisites: JDK 17+ and JUnit 4 (`junit-4.13.2.jar`, `hamcrest-core-1.3.jar`).

**Run the tests** (the game logic does not need the GUI library):

```bash
mkdir -p out
javac -cp junit-4.13.2.jar -d out \
  src/game2048/{Board,BoardLogger,Game,InputSource,Model,Side,Tile}.java tests/game2048/*.java
java -cp out:junit-4.13.2.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore \
  game2048.TestModel game2048.TestEmptySpace game2048.TestMaxTileExists \
  game2048.TestAtLeastOneMoveExists game2048.TestUpOnly \
  game2048.TestArgsConstructor game2048.TestEmptyConstructor
```

**Play the game**: the GUI classes (`GUI`, `BoardWidget`, `Main`) depend on the CS 61B
`ucb` library (`ucb.gui2`, `ucb.util`), which is distributed by the course and is not
included here. With that library on the classpath:

```bash
javac -cp ucb.jar -d out src/game2048/*.java
java -cp out:ucb.jar game2048.Main            # optional: --seed=NUM --log=FILE
```

Use the arrow keys to tilt the board.

## Tech Stack

Java 17, Java AWT/Swing (via the course `ucb.gui2` wrapper), JUnit 4.

## Acknowledgments

Built for UC Berkeley CS 61B (Data Structures). Skeleton code, GUI, and tests were provided
by the course staff (P. N. Hilfinger, Josh Hug, Omar Khan, Zoe Plaxco and others);
I implemented the game logic in `Model.java`.
