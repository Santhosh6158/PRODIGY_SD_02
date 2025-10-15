Number Guessing Game

A simple Python command-line game where the user tries to guess a randomly selected number between 1 and 10. The game provides feedback on each guess and tracks the number of attempts.

Features

    Random number generation between 1 and 10
    User-friendly prompts and feedback
    Input validation with error handling
    Tracks number of attempts until correct guess

File Structure

guess.py # Main game logic README.md # Project documentation

How to Run

python guess.py

Works with both Python 2 and Python 3. If using Python 2, replace print() with print "" syntax.

Sample Output

Welcome to the Guessing Game! I have selected a number between 1 and 10. Can you guess it? Enter your guess: 4 Too low! Try again. Enter your guess: 8 Too high! Try again. Enter your guess: 6 🎉 Congratulations! You guessed the number 6 in 3 attempts.
