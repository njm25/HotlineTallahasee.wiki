## Introduction

Welcome to our Godot game project! This project focuses on modularity and reusability to ensure scalability and easy collaboration. The game consists of multiple components, including various types of enemies, weapons, modifiers, and regions. Each element is organized in a structured way to allow easy modification and extension.

Our goal is to create an engaging experience by leveraging dynamic enemy behaviors, customizable player modifiers, and diverse gameplay areas. We use the Godot engine with .NET capabilities, utilizing GDScript to extend functionalities for more complex interactions.

## File Structure Overview

- **`assets/`**: Contains all visual and audio assets for the game.
- **`godotgif/`**: Manages animated GIFs used for visual effects.
- **`objects/`**: Contains all in-game objects, including:
  - **`box/`**: Represents a simple interactive box.
  - **`enemies/`**: Defines various enemy types with different behaviors.
  - **`maps/`**: Represents the different regions or levels in the game.
  - **`modifier/`**: Implements effects that modify player or weapon properties.
  - **`player/`**: Contains scripts related to player controls and inventory.
  - **`weapons/`**: Represents different weapons and their associated projectiles.
  - **`world/`**: Defines world elements like boundaries and camera control.

## Code Structure

- **Godot Scene System**: The project uses Godot's scene system extensively, with each game object represented by `.tscn` files and corresponding scripts (`.gd`).
- **Enemy Behavior**: Enemies inherit behavior from a base `Enemy.gd` script, which manages health, movement, and attack patterns. Each enemy type extends this functionality for unique behavior.
- **Modifiers and Player Abilities**: Modifiers such as `PlayerSpeed.gd` add various effects, making gameplay more engaging and customizable.
- **Weapons and Projectiles**: Weapons are implemented through reusable scripts, allowing easy addition of new weapons by inheriting from the base classes.

## Getting Started

If you're new to the project, go to the [Getting Started Guide](./Getting-Started) to learn how to download, set up, and import the project into Godot.

## Summary

The project is designed for modularity and ease of extension, allowing developers to easily add new enemies, weapons, modifiers, and gameplay areas. By organizing the game elements into distinct components, the codebase ensures a consistent approach for future updates and new features.