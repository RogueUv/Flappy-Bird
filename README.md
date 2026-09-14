# 🐦 Flappy Bird

A 2D arcade-style game inspired by the classic **Flappy Bird**, developed using **Unity** and **C#**.

The project focuses on implementing core game-development concepts such as player movement, physics-based gameplay, obstacle generation, collision detection, scoring, and game-state management.

## 🎮 Features

* Physics-based bird movement
* Tap/click-based player controls
* Continuously moving obstacles
* Randomized pipe generation
* Collision detection
* Score tracking system
* Game Over functionality
* Restart gameplay
* Increasing gameplay challenge
* 2D game environment and UI

## 🛠️ Technologies Used

* **Unity**
* **C#**
* **Unity 2D Physics**
* **Unity Game Engine**
* **Visual Studio / VS Code**

## 🎯 Gameplay

The objective is to control the bird and navigate it through the gaps between the pipes without colliding with them.

The player earns points by successfully passing through obstacles.

### Controls

| Input               | Action            |
| ------------------- | ----------------- |
| Space / Mouse Click | Make the bird fly |
| Restart Button      | Restart the game  |

## 🔄 Game Flow

```text
Start Game
    ↓
Player Input
    ↓
Bird Flap / Upward Movement
    ↓
Gravity Pulls Bird Down
    ↓
Obstacle Movement
    ↓
Collision Detection
    ↓
 ┌───────────────┐
 │               │
No Collision   Collision
 │               │
 ↓               ↓
Increase Score  Game Over
 │               │
 ↓               ↓
Continue       Restart
```

## 🧠 Core Game Mechanics

### 1. Player Movement

The bird's movement is controlled through player input. A flap applies upward force while gravity continuously pulls the bird downward.

Example concept:

```csharp
if (Input.GetKeyDown(KeyCode.Space))
{
    rb.velocity = Vector2.up * flapForce;
}
```

### 2. Obstacle Generation

Pipe obstacles are spawned at regular intervals with varying vertical positions to create different gameplay challenges.

### 3. Obstacle Movement

The pipes continuously move from right to left, creating the illusion that the bird is moving forward.

### 4. Collision Detection

Unity's 2D collision system detects interactions between the bird, pipes, and boundaries.

A collision triggers the Game Over state.

### 5. Score System

The player's score increases when the bird successfully passes through a pipe.

```text
Pipe Passed
     ↓
Score +1
     ↓
Update UI
```

### 6. Game State Management

The game manages different states such as:

```text
START
  ↓
PLAYING
  ↓
GAME OVER
  ↓
RESTART
  ↓
PLAYING
```

## 📂 Project Structure

```text
Flappy-Bird/
│
├── Assets/
│   ├── Scenes/
│   ├── Scripts/
│   ├── Prefabs/
│   ├── Sprites/
│   └── Audio/
│
├── Packages/
├── ProjectSettings/
│
├── README.md
└── .gitignore
```

> Update the structure if your repository uses different folder names.

## 🚀 Getting Started

### Prerequisites

* Unity Hub
* Unity Editor
* Basic knowledge of Unity and C#

### Clone the Repository

```bash
git clone https://github.com/RogueUv/Flappy-Bird.git
```

Navigate to the project:

```bash
cd Flappy-Bird
```

Open the project using **Unity Hub**.

Open the main scene and press **Play** to start the game.

## 🎮 Gameplay Concepts Demonstrated

This project demonstrates practical implementation of:

* Object-Oriented Programming
* Unity GameObjects and Components
* Rigidbody2D Physics
* Collision Detection
* Prefabs
* Instantiation and object spawning
* Player Input Handling
* UI and Score Management
* Game State Management
* Scene Management
* C# Scripting
* 2D Game Development

## 🔮 Future Improvements

Possible improvements include:

* High-score persistence
* Sound effects and background music
* Difficulty progression
* Multiple bird skins
* Animated sprites
* Start menu and pause menu
* Mobile touch controls
* Leaderboard system
* Object pooling for optimized obstacle management

## 💡 What I Learned

Through this project, I gained practical experience in developing a complete 2D game using Unity and C#, including physics-based movement, collision handling, procedural obstacle spawning, scoring, UI interaction, and game-state management.

