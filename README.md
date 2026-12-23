# Java Arcade Games

Three arcade games in Java Swing, from high school and my first year of college. They're early work, kept here as a record of where I started.

| Game | Main class | Controls |
| --- | --- | --- |
| Flappy Bird | `com.gmail.jhanna.FlappyBird` | Space to flap, P to pause |
| Pacman | `com.hcstonline.jhanna2.Pacman` | Arrow keys |
| Tetris | `com.gmail.jhanna7010.Tetris` | Left/Right to move, Up/Down to rotate, Space to drop, D to move down one line, P to pause |

## Run a game

Needs JDK 17 or newer. From the repo root:

```bash
cd Pacman
javac -d bin $(find src -name '*.java')
java -cp bin com.hcstonline.jhanna2.Pacman
```

Use the same steps for the other two with their own folder and main class. Compile into `bin`, because the games find their images and sounds relative to that folder.

## Credits

Tetris follows [Jan Bodnar's ZetCode tutorial](https://zetcode.com/). It was a learning exercise, not an original design. Flappy Bird and Pacman are fan recreations. The Pacman ghosts and icons are original drawings. The Pac-Man logo, the Flappy Bird artwork and both sets of characters belong to their owners.
