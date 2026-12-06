
<div align="center">

# 🎯 Number Guessing Game

### Mini Project 02 | 30 Days Python Series

### Day 14 — Coding Clueless Telugu

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-brightgreen?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-02-yellow?style=for-the-badge)
![Day](https://img.shields.io/badge/Day-14%2F30-blueviolet?style=for-the-badge)

**Clueless Today, Coder Tomorrow!**

</div>

---

## 📖 About the Project

The Number Guessing Game is our second
mini-project in the 30-Day Python Series
by Coding Clueless Telugu.

The computer generates a random number
between 1 and 100, and the player must
guess the correct number using hints.

This project demonstrates how Python
fundamentals can be combined to create
an interactive game.

---

## ✨ Features

- Random number generation
- Interactive gameplay
- Numbers between 1 and 100
- Too High and Too Low hints
- Attempt counter
- Unlimited guessing attempts
- Automatic game completion

---

## 🧠 Concepts Covered

| Concept | Purpose |
|---|---|
| random module | Generate random numbers |
| randint() | Select a random integer |
| Variables | Store game data |
| input() | Accept player guesses |
| int() | Convert input to integers |
| while loop | Repeat the game |
| if-elif-else | Compare guesses |
| += operator | Count attempts |
| break | Exit the loop |

---

## ⚙️ How It Works

1. Generate a random number from 1 to 100.
2. Initialize the attempt counter to zero.
3. Ask the player to guess a number.
4. Increase the attempt counter.
5. Compare the guess with the secret number.
6. Display Too Low or Too High hints.
7. Repeat until the correct number is guessed.
8. Display the total attempts and end the game.

---

## 🔄 Game Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Generate Random Number]
    B --> C[Set Attempts to Zero]
    C --> D[Enter Guess]
    D --> E[Increase Attempts]
    E --> F{Compare Guess}
    F -->|Too Low| G[Print Too Low]
    F -->|Too High| H[Print Too High]
    G --> D
    H --> D
    F -->|Correct| I[Display Correct and Attempts]
    I --> J([End])
```

---

## 💻 Source Code

[View number_guessing_game.py](number_guessing_game.py)

---

## 🚀 How to Run

Make sure Python 3 is installed.

Download the number_guessing_game.py file
and execute:

```bash
python number_guessing_game.py
```

No external libraries are required.
The random module is included with Python.

---

## 📌 Sample Output

```text
Welcome to the Number Guessing Game!
Guess a number between 1 and 100.
Guess a number: 50
Too High!
Guess a number: 25
Too Low!
Guess a number: 37
Correct!
Attempts: 3
```

The secret number and results will vary
each time the game is played.

---

## 🎯 Practice Challenges

Try improving this project by adding:

- Easy, Medium and Hard difficulty levels
- Limited guessing attempts
- Score calculation
- Input validation
- Play Again option
- High score tracking
- Multiplayer mode

Challenge yourself to implement these
features independently!

---

## ❓ Interview Questions

1. What is the random module in Python?
2. How does random.randint() work?
3. What is the purpose of a while loop?
4. What does while True mean?
5. How does the break statement work?
6. What is the difference between break and continue?
7. What is the purpose of if-elif-else?
8. How does the += operator work?
9. What is an infinite loop?
10. How can we handle invalid user input?

---

## 📁 Project Structure

```text
02-number-guessing-game/
├── number_guessing_game.py
└── README.md
```

---

## 📚 Explore More Projects

- [Project 01 - Python Calculator](../01-calculator/)
- [Back to 30 Days Python Series](../../README.md)

---

## 🌐 Connect With Us

- [Instagram](https://www.instagram.com/codingcluelesstelugu/)
- [YouTube](https://www.youtube.com/@codingcluelesstelugu)
- [GitHub](https://github.com/CodingCluelessTelugu)

---

<div align="center">

⭐ Star this repository if you enjoyed the project!

**Learn • Code • Build • Repeat**

**Made with ❤️ for the Telugu Coding Community**

### Clueless Today, Coder Tomorrow!

</div>
