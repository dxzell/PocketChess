# PocketChess

PocketChess is a Java-based Minecraft plugin designed
to bring chess into Minecraft, using a modular and
object-oriented architecture.

## Project Structure

The project is organized into three Maven modules:

- **pocket-chess-api** – API definitions and abstractions.
- **pocket-chess-common** – Shared logic and implementations.
- **pocket-chess-spigot** – Minecraft-specific integration.

This separation aims to improve maintainability,
extensibility and separation of concerns.

## Commands

| Command | Description |
| --- | --- |
| `/chess duel <player> <timeMode>` | Challenges a player to a chess match. |
| `/chess accept <player>` | Accepts a duel request. |
| `/chess decline <player>` | Declines a duel request. |
| `/chess open` | Opens the chess board of an active game. |
| `/chess help [page]` | Displays the available commands. |

Available time modes:

`1`, `1|1`, `2|1`, `3`, `3|2`, `5`, `5|5`, `5|2`,
`10`, `10|5`, `15|10`, `30`, `60`, `120`, `180`, `240`, `300`

The format represents the starting time in minutes
and an optional increment in seconds per move.
The tab completion lists every valid mode.

Example: `/chess duel Dxxzel 5|2`

All relevant commands support tab completion.

## Technologies

- Java 21
- Spigot API
- Google Guice (Dependency Injection)
- Lombok
- Apache Maven

## Build

Clone the repository and build the project using Maven:

    git clone https://github.com/dxzell/PocketChess.git
    cd PocketChess
    mvn clean package
