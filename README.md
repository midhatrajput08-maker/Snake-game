# Snake Game — Data Structures Lab

A Java Swing Snake game designed to demonstrate core data structures:
- **Deque (`ArrayDeque<Point>`)** stores the snake's coordinates. The head is at the front; movement adds a new head and usually removes the tail.
- **2D array (`int[][]`)** represents the board cells: empty, snake, or food.
- **Queue (`Queue<Direction>`)** buffers direction input so rapid key presses can be processed in order.

## Requirements
- JDK 17 or newer recommended (uses standard Java/Swing only)
- IntelliJ IDEA, Eclipse, or another Java IDE

## Run in IntelliJ IDEA
1. Extract the ZIP file.
2. Open the extracted `SnakeGameProject` folder as a project.
3. Mark `src` as the Sources Root if your IDE does not do this automatically.
4. Run `snakegame.Main`.

## Run from a terminal
From the `SnakeGameProject` folder:

```bash
javac -d out src/snakegame/*.java
java -cp out snakegame.Main
```

## Controls
- Arrow keys: move
- P: pause/resume
- R: restart after game over (or at any time)

## Game rules
- Eat red food to earn 10 points and grow by one segment.
- Hitting a wall or the snake's body ends the game.
- Reversing directly into the opposite direction is ignored.
- Food is placed only on an unoccupied cell.
- The game ends with a win if every board cell is occupied.

## Project structure
- `Main.java` — launches the Swing window.
- `Direction.java` — movement directions and coordinate calculations.
- `Snake.java` — Deque-based body and movement operations.
- `Board.java` — 2D grid and cell states.
- `Food.java` — random food placement on empty cells.
- `GamePanel.java` — game loop, keyboard input queue, collisions, score, and rendering.
- `PROJECT_REPORT.md` — editable project report draft.
- `TEST_CASES.md` — test plan and results checklist.
- `VIVA_QUESTIONS.md` — preparation questions and answers.

## Before submission
Run and test the project on your own computer, add your team/course details to the report, and replace the test checklist with results from tests you actually perform. Be ready to explain each data structure and the code.
