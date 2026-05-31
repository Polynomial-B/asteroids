# Asteroids

A classic Asteroids arcade game clone built with Python.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/uv-Package_Manager-FFD43B?logo=python&logoColor=black)](https://docs.astral.sh/uv/)
[![Pygame](https://img.shields.io/badge/Pygame-2.x-2D3748?logo=python&logoColor=white)](https://www.pygame.org/)

## About

A Python implementation of the classic Asteroids game where the player controls a spaceship, shoots asteroids, and avoids collisions.

## Game Features

- Player-controlled spaceship with rotation and thrust
- Asteroid field that splits into smaller pieces when shot
- Collision detection between ship, shots, and asteroids
- Score tracking
- Logger for game events

## Tech Stack

- Python 3
- Pygame
- uv

## How to Play

- **Rotate left/right** – Steer your spaceship using A and D
- **Thrust** – Move forward and backwards using W and S
- **Shoot** – Fire projectiles at asteroids using SPACEBAR

Asteroids break into smaller pieces when shot, depending on their size. The game ends when the ship collides with an asteroid. 

## Installation & Setup

### Prerequisites

- Python 3.8 or later
- uv

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/Polynomial-B/asteroids.git
   cd asteroids
   ```

2. Install dependencies with uv
   ```bash
   uv sync
   ```

3. Run the game
   ```bash
   python main.py
   ```

## Future Updates

- **Power-ups** – Shields, rapid fire, and extra lives
- **Sound effects** – Shooting, explosions, and thrusters
- **High score tracking** – Save scores locally or to a leaderboard
- **Multiple levels** – Increasing asteroid speeds and spawn rates
- **Visual effects** – Explosions, particle system, and screen shake
- **Pause menu** – In-game menu with restart option

## Project Structure

```text
asteroids/
├── main.py
├── player.py
├── asteroid.py
├── asteroidfield.py
├── shot.py
├── circleshape.py
├── constants.py
├── logger.py
├── pyproject.toml
├── uv.lock
└── .gitignore
```
