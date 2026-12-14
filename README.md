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
