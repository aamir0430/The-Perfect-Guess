# Number Guessing Game

A simple command-line game where the computer picks a random number between 1 and 100, and you try to guess it. After each guess, the game tells you whether to guess higher or lower, until you find the correct number.

## How It Works

1. The program picks a random integer between 1 and 100.
2. You enter a guess.
3. The program responds with:
   - `"Lower no. please"` if your guess is too high
   - `"Higher no. please"` if your guess is too low
4. This repeats until you guess correctly.
5. The program prints the number and the total number of attempts it took.

## Requirements

- Python 3

No external libraries are needed — the game only uses Python's built-in `random` module.

## Usage

Run the script from the command line:

```bash
python main.py
```

Then follow the prompts:

```
Guess the no.: 50
Higher no. please
Guess the no.: 75
Lower no. please
Guess the no.: 63
You have guessed the no. 63 correctly in 3 attempts.
```

## File Structure

```
.
├── main.py     # Main game script
└── README.md   # Project documentation
```

## Possible Improvements

- Handle non-numeric input gracefully (currently `int(input(...))` will crash on invalid input).
- Allow the player to set a custom range instead of the fixed 1–100.
- Add a maximum number of guesses / limited attempts mode.
- Let the player choose to play again without restarting the script.
