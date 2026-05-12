# Python Math Blaster: Two-Section Timed Reasoning Challenge

A timed multiple-choice reasoning game built in Python using Jupyter Notebook. The game combines numerical questions, logical sequence questions, lives, scoring, timing, increasing difficulty and final performance statistics.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [How to Play](#how-to-play)
- [Game Features](#game-features)
- [Python Concepts Used](#python-concepts-used)
- [Testing](#testing)
- [Limitations](#limitations)
- [Lessons Learned](#lessons-learned)
- [Future Improvements](#future-improvements)
- [Commit History](#commit-history)
- [Repository Link](#repository-link)
- [Author](#author)

## Overview

Math Blaster is a timed reasoning game with two sections:

1. Numerical Reasoning
2. Logical Reasoning

The player answers multiple-choice questions under a time limit. Correct answers increase the score, while wrong, invalid, or slow answers reduce the player's lives. After both sections are completed, the game displays final statistics including score, accuracy, response time, highest level reached and a performance rating.

## Requirements

This project uses Python 3 and was created in Jupyter Notebook.

Only built-in Python libraries are used:

| Library | Purpose |
|---|---|
| `random` | Generates random questions and answer options |
| `time` | Measures the player's response time |

No extra packages need to be installed.

## Project Structure

```text
Math-Blaster-Python-Game/
├── python_game_math_blaster.ipynb     # Main Jupyter Notebook game file
├── math_blaster_flowchart.png         # Flowchart showing the game logic
├── README.md                          # Project information and instructions
└── .gitignore                         # Git ignore file
```

## How to Run

1. Open `python_game_math_blaster.ipynb` in Jupyter Notebook.
2. Run the notebook cells from top to bottom.
3. After the main code has been run, run the game start cell:

```python
replay_game()
```

4. Follow the instructions shown in the notebook output.

## How to Play

- The game has two sections: Numerical Reasoning and Logical Reasoning.
- Each section has up to 5 questions.
- The player starts each section with 3 lives.
- Each question has four answer options: A, B, C or D.
- The player has 5 seconds to answer each question once it appears.
- Correct answers increase the score.
- Wrong, invalid, or slow answers lose 1 life.
- Difficulty increases as the player moves through each section.
- Final statistics are shown after both sections.
- The player can choose whether to replay the full challenge.

## Game Features

- Two reasoning sections
- Multiple-choice question format
- Timed answers
- Score and lives system
- Increasing difficulty across each section
- Input validation
- Section summaries
- Final combined statistics
- Replay option
- Performance rating based on accuracy and response time

## Python Concepts Used

This project demonstrates:

- Variables and constants
- Strings, lists and dictionaries
- Functions
- For loops and while loops
- If, elif and else statements
- Random number generation using `random`
- Timing using `time`
- Input validation using `.strip()` and `.upper()`
- Global counters
- Basic statistics, including accuracy, average response time and best response time

## Testing

The game was tested manually in Jupyter Notebook by playing through the full challenge and checking the main features.

| Test | Expected Result | Result |
|---|---|---|
| Enter a correct answer | Score increases and correct counter updates | Passed |
| Enter a wrong answer | Player loses 1 life and wrong counter updates | Passed |
| Enter an invalid answer, such as @ | Player loses 1 life and invalid counter updates | Passed |
| Take longer than the time limit | Player loses 1 life and slow counter updates | Passed |
| Complete Numerical Reasoning section | Logical Reasoning section starts next | Passed |
| Complete both sections | Final combined statistics are shown | Passed |
| Choose replay option | Game restarts or exits correctly | Passed |

## Limitations

One limitation is that the player must answer using A, B, C or D rather than typing the numerical answer directly. Lowercase letters still work because the input is converted to uppercase using `.upper()`.

Another limitation is that the timer does not automatically stop the input box after 5 seconds. Instead, the game records the time taken and checks whether the answer was too slow after submission.

The game is also text-based, so it does not include a graphical interface, sound effects or animations.

## Lessons Learned

This project showed the importance of planning before coding. Creating the flowchart and function skeleton first made it easier to understand the game structure before adding the full logic.

I also learned the value of breaking a program into smaller functions. Each function has a clear purpose, such as generating questions, creating answer options, checking input, updating score, or displaying statistics.

Input validation was also important. The game handles unexpected inputs by cleaning the player's answer using `.strip()` and `.upper()` before checking whether it is valid.

Using Git and GitHub helped me manage the project in stages. I used commits to save the planning version, working game version and final documented version, which made the development process easier to track.

## Future Improvements

Possible future improvements include:

- Adding a graphical interface using Pygame or Tkinter
- Adding more question types
- Saving high scores
- Adding difficulty settings
- Allowing users to type numerical answers directly
- Adding a larger question bank
- Adding user profiles and progress tracking

## Commit History

The project was developed using staged Git commits:

1. `Add initial game structure and flowchart`
   - Added the project idea, rules, flowchart, pseudocode, settings, counters and function skeleton.

2. `Add two-section timed reasoning game`
   - Added the working game logic, including question generation, timer, score, lives, sections, final statistics and replay option.

3. `Add documentation and final project polish`
   - Added docstrings, testing notes, evaluation, README updates and final clean-up.

4. `Add GitHub repository link to README`
   - Added the published GitHub repository link to the README file.

## Repository Link

GitHub repository: https://github.com/DaniCreanga/Math-Blaster-Python-Game

## Author

Created by Daniel Creanga as part of a Python game project.