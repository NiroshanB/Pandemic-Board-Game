# Pandemic - Competitive Board Game
**CMPT 276 Group Project**

## Project Overview
This project is a competitive reimplementation of the popular board game *Pandemic*. Unlike the original cooperative game, our version focuses on players competing against one another to reach a cure at the end of the map. Players representing different countries (Canada, India, China, USA, etc.) must traverse a unique path to reach the "Cure Cell" and eradicate the plague in their respective country before time runs out.

The game features trivia challenges, chance encounters, and a strategic upgrade system, all built using Python and Pygame.

## Gameplay & Mechanics
### Objective
The goal is to traverse a 15-cell path and reach the final "Cure" cell before the global timer hits **0**. If the timer runs out, all players who haven't reached the cure lose. If multiple players reach the cure, they are all considered winners.

### Key Features
* **Competitive Racing**: Up to 4 human players and 1 AI opponent race to the finish.
* **AI Opponent**: Includes an AI player ("Swiss") with adjustable difficulty (Easy, Medium, Hard) that adapts its strategy based on the difficulty setting.
* **Trivia System**: Players encounter Trivia Cells where answering geography-based questions correctly grants bonuses (e.g., skipping cells), while incorrect answers result in penalties.
* **Chance Cards**: Hidden cards on the board can randomly help (positive effects) or hinder (negative effects) a player's progress.
* **Upgrade Store**: Players earn points to purchase upgrades:
    * Move yourself forward.
    * Push an opponent back one space.
    * Reset an opponent to the start.
* **Save/Load System**: The game supports saving current progress to a JSON file and loading it later to continue the session.

## Installation & Execution

### Prerequisites
* Python 3.x
* Pygame library

### Setup
1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    ```
2.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: Ensure `pygame` is installed)*
3.  **Run the Game**:
    ```bash
    python3 pandemic.py
    ```
   

## Controls & Interface
* **Main Menu**: Start a New Game, Load Game, Select Difficulty, or view specific "How To Play" instructions.
* **In-Game**:
    * **Roll**: Click the "Roll" button to move.
    * **Buy Upgrades**: Access the upgrade menu to spend points on advantages.
    * **Save**: Click the save icon to store your game state.

## Project Structure
* `pandemic.py`: The main entry point and game loop. Handles state management and rendering.
* `board.py`: Manages the board layout, cell generation, and visual assets.
* `player.py` & `dice.py`: Handles player logic, movement, and dice roll mechanics.
* `TriviaCard.py` & `QuestionsList.py`: Manages the trivia questions and card logic.
* `game_data.json`: Stores the save state of the game (player positions, points, timer).

## Contributors
Developed by the CMPT 276 Group.
* **Niroshan Benjamin**
* **Abdullah Naeem**
* **Jaideep Sehdev**
