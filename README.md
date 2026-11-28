# Ma+h Her0 (Math Hero)

Math Hero is a 2D educational game developed in C++ using OpenGL and GLUT. Players solve a stream of animated arithmetic equations against a 60-second timer, earning points for correct answers and competing against a local high-score ranking.

**Technologies:** C++ · OpenGL · GLUT · Code::Blocks · Xcode

**Original team repository:** [norinhossamm/MathHer0](https://github.com/norinhossamm/MathHer0)

## Features

- Randomized addition, subtraction, and multiplication problems with integer operands from 1 to 9.
- Three vertically arranged equations that move upwards through the game window.
- Easy, Medium, and Hard settings that adjust the animation speed.
- Keyboard-based answer submission, including negative integers.
- A 60-second countdown, live score, game-over screen, and ranking display.
- Mouse-driven main menu with Play, Highscores, and Quit options.

## Game interface

### Main menu

Choose a difficulty level and start the game, view the high-score table, or exit.

![Main menu](https://github.com/user-attachments/assets/3c098dcd-e9d5-4abc-a987-48a6ac9faa69)

### Gameplay

Three equations move vertically along the center of the screen. The current score and remaining time are displayed at the top. Each correct submission earns one point.

![Gameplay](https://github.com/user-attachments/assets/8d185fa8-1136-4733-91f3-faff490b50d6)

### Game over and rankings

When the timer expires, the game displays the player's final score and rank. The high-score screen shows the six highest entries in a session-local ranking table initialized with sample scores.

![Game over](https://github.com/user-attachments/assets/d0dad688-f726-492c-b019-1baa891adad5)

![High scores](https://github.com/user-attachments/assets/85328137-5a96-44f1-9727-930c9889fb15)

*Screenshots from the [original team repository](https://github.com/norinhossamm/MathHer0).*

## Technical implementation

| Component | Implementation |
| --- | --- |
| Graphics | OpenGL 2D orthographic projection, geometric primitives, bitmap text, double buffering |
| Game state | Menu, gameplay, high scores, and game-over screens |
| Equation generator | Random integer operands, shuffled arithmetic operators, stored equations and answers |
| Input | GLUT mouse, keyboard, and special-key callbacks |
| Animation | GLUT timer callbacks, vertical position updates, cycling equation groups |
| Scoring | Integer answer comparison and descending score sorting with `std::vector` |

## Build and run

### Prerequisites

- A C++17-compatible compiler
- OpenGL and GLU development libraries
- GLUT or FreeGLUT development libraries
- CMake 3.16+ for the CMake build

### CMake

On Ubuntu/Debian, install the dependencies:

```bash
sudo apt install build-essential cmake freeglut3-dev libglu1-mesa-dev
```

On macOS, install the Xcode command-line tools and CMake; the source uses the system OpenGL and GLUT frameworks. OpenGL is a legacy API on macOS.

From the project directory:

```bash
cmake -S . -B build
cmake --build build
```

Launch the generated `MathHero` executable (typically `./build/MathHero` on Linux or macOS). A graphical desktop session is required.

### Windows / Code::Blocks

Open `Math Hero.cbp` in Code::Blocks with a C++17-capable MinGW compiler. Install a matching GLUT distribution and configure the compiler and linker search paths if needed. The project links `glut32`, `opengl32`, `glu32`, `winmm`, and `gdi32`. Build and run the project from the IDE. If using FreeGLUT instead of classic GLUT, adjust the GLUT library name to match the installed library.

The original team repository also provides an Xcode project archive for macOS.

## Controls

| Input | Action |
| --- | --- |
| Left mouse click | Select a menu option or difficulty |
| 0–9 and `-` | Enter an integer answer |
| Enter | Submit an answer |
| F1 | Restart from the game-over screen |
| F2 | Return to the main menu from game over or high scores |

## Team

- Norin Hossam — [@norinhossamm](https://github.com/norinhossamm)
- Zyad Shrin — [@ZyadAlaam](https://github.com/ZyadAlaam)

Developed as an undergraduate Computer Graphics team project.
