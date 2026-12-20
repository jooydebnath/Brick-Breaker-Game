# Brick Breaker Game

A classic Brick Breaker (Breakout) game built in **Java Swing** with Maven. Move the paddle, bounce the ball, and clear all the bricks.

## Controls

- **← / → arrow keys** — move the paddle left and right

## Project structure

The Maven project lives in the `Brick-Breaker-Game/` subfolder:

```
Brick-Breaker-Game/
  pom.xml
  src/main/java/com/mycompany/brick/
    MyApp.java          Entry point (main class) — creates the game window
    GamePlay.java       Game panel: rendering, ball/paddle logic, keyboard input
    MapGenerator.java   Brick layout generator
```

## Run it

Requires a JDK and Maven.

```bash
cd Brick-Breaker-Game
mvn compile
java -cp target/classes com.mycompany.brick.MyApp
```

## Tech

Java · Swing (`javax.swing`/`java.awt`) · Maven

## License

Personal project — all rights reserved.
