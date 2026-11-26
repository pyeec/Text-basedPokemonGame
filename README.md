# Pokémon Ga-Olé Game

## Project Overview

The Pokémon Ga-Olé Game is a Java-based console application inspired by the Pokémon Ga-Olé arcade game. Players can encounter wild Pokémon, capture Pokémon, form battle teams, participate in battles, collect Ga-Olé Disks, and compete for high scores.

This project demonstrates the implementation of Object-Oriented Programming (OOP) concepts through an interactive and menu-driven gaming application.

## Features

### Pokémon Encounter and Capture
- Random generation of wild Pokémon.
- Multiple Pokémon rarity levels: Common, Uncommon, and Rare.
- Probability-based Pokémon capture system.
- Capture probability determined by Pokémon rarity and selected Poké Ball.

### Battle System
- Selection of two Pokémon to form a battle team.
- Turn-based attack simulation.
- Damage calculation based on attack power and type effectiveness.
- Pokémon HP management and fainting detection.
- Capture attempts after defeating wild Pokémon.
- Battle results based on successful Pokémon captures.

### Poké Ball System
Players can choose from four types of Poké Balls:

| Poké Ball | Capture Multiplier |
|-----------|-------------------|
| Poké Ball | 1.0x |
| Great Ball | 1.5x |
| Ultra Ball | 2.0x |
| Master Ball | Guaranteed Capture |

### Ga-Olé Disk Collection
- Store captured Pokémon in Ga-Olé Disks.
- Customizable disk information, including grade, Z-Move, collection number, defense, and speed.
- Display collected Ga-Olé Disks.

### Score System
- Battle scores calculated based on team HP, battle turns, successful captures, and Pokémon rarity.
- Score penalties for escaped Pokémon.
- Display the top five scores.

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Java Collections Framework
- Visual Studio Code
- Git and GitHub

## Object-Oriented Programming Concepts

- Encapsulation: Private attributes with getter and setter methods.
- Abstraction: Separating battle, capture, scoring, and collection management into dedicated methods and classes.
- Composition: Managing Pokémon collections, battle teams, Poké Balls, and Ga-Olé Disks through related objects.

## Project Structure

    PRG1203/
    ├── bin/
    ├── src/
    │   ├── GameEngine.java
    │   ├── Pokemon.java
    │   ├── PokemonDatabase.java
    │   ├── Player.java
    │   ├── Pokeball.java
    │   ├── GaOleDisk.java
    │   └── ScoreSystem.java
    └── README.md

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 17 or above
- Visual Studio Code or another Java-compatible IDE

### How to Run

1. Clone or download this repository.
2. Open the project folder in your preferred IDE.
3. Locate the Java file containing the main() method.
4. Compile and run the program.
5. Follow the instructions displayed in the terminal.

## How to Play

1. Enter your trainer name.
2. Encounter three randomly generated wild Pokémon.
3. Select a Pokémon to capture.
4. Receive additional Pokémon to form your collection.
5. Select two Pokémon for your battle team.
6. Battle against wild Pokémon.
7. Choose a Poké Ball to attempt a capture.
8. Optionally store captured Pokémon in Ga-Olé Disks.
9. Receive your battle score.
10. Return to the main menu to continue playing.

## Main Menu

| Option | Description |
|--------|-------------|
| 1 | Start a new battle |
| 2 | View top scores |
| 3 | Display collected Ga-Olé Disks |
| 4 | Exit the game |

## Future Improvements

- Implement enemy attacks and player defeat conditions.
- Introduce limited Poké Ball inventories.
- Expand the Pokémon database.
- Implement additional Pokémon type effectiveness rules.
- Introduce a graphical user interface (GUI).
- Implement persistent Pokémon collection storage.

## Disclaimer

This project is developed for academic and educational purposes only. Pokémon and Pokémon Ga-Olé belong to their respective intellectual property owners. This project is not affiliated with or endorsed by the official Pokémon franchise.