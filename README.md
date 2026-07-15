# Aman-Anand-mini-project

# 🪨 📄 ✂️ Rock, Paper, Scissors (Mini Project #2)

Welcome to my second Python mini-project! This is a clean and simple command-line game that lets a human player challenge the computer in a classic game of Rock, Paper, Scissors.

## 🎯 Project Objective
The goal of this project was to practice core programming fundamentals in Python:
* Handling user input and data normalization (`.lower()`).
* Implementing conditional logic (`if`, `elif`, `else`) to handle multiple outcomes.
* Working with external Python libraries (the `random` module).

## ⚡ Game Rules
* **Rock** beats **Scissors**
* **Paper** beats **Rock**
* **Scissors** beats **Paper**
* Same choices result in a **Tie**

## 💻 How the Code Works
1. **Setup:** The program imports the `random` module and defines the game options.
2. **Input:** It asks for your choice and automatically converts it to lowercase so capitalization won't break the game.
3. **AI Move:** The computer randomly selects its move using `random.choice()`.
