# CodeAlpha_HangmanGame

## Project Overview
This project is a simple console-based Hangman Game developed using Python as part of the CodeAlpha Python Programming Internship.

The computer randomly selects a word from a predefined list of five words, and the player has to guess the word one letter at a time. The player is allowed a maximum of 6 incorrect guesses.

## Features
- Random word selection from a list of 5 predefined words.
- User-friendly console interface.
- Allows players to guess one letter at a time.
- Displays correctly guessed letters.
- Tracks incorrect guesses from 1 to 6.
- Displays a winning message when the word is guessed correctly.
- Displays a game-over message when all 6 incorrect attempts are used.

## Technologies Used
- Python 3
- Random Module
- While Loop
- For Loop
- If-Else Statements
- Lists and Strings

## Python Concepts Implemented
1. **Random Module:** Selects a random word from the predefined list.
2. **While Loop:** Continues the game until the player wins or reaches the maximum number of incorrect guesses.
3. **If-Else Statements:** Checks whether the guessed letter is correct or incorrect.
4. **Strings:** Handles the selected word and user input.
5. **Lists:** Stores the predefined words and previously guessed letters.

## How to Run the Project

**Step 1:** Clone or download this repository.

**Step 2:** Open the project folder in VS Code or any Python IDE.

**Step 3:** Run the following command in the terminal:

```bash
python main.py
```

**Step 4:** Start guessing the letters and try to find the hidden word within 6 incorrect attempts.

## Game Rules
- The computer randomly selects one word.
- Guess one letter at a time.
- Correct guesses reveal the corresponding letters.
- Incorrect guesses increase the attempt counter.
- The player gets a maximum of 6 incorrect guesses.
- Guess the complete word before running out of attempts to win.

## Project Structure

```text
CodeAlpha_HangmanGame/
│
├── main.py
└── README.md
```

## Internship Information
**Organization:** CodeAlpha

**Domain:** Python Programming

**Project:** Hangman Game

## Author
Developed as part of the CodeAlpha Python Programming Internship.

---

*Thank you for visiting this project!*
