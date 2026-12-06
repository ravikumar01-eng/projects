# Web Development Projects

A collection of practical web development projects built while learning and improving front-end development skills.

## Projects

### 1. AI Logic-Based Sector Analyzer

[**Live Demo**](https://ravikumar01-eng.github.io/projects/) · [**View Source Code**](https://github.com/ravikumar01-eng/projects)

A responsive, dark-themed dashboard that evaluates a sector using user-provided ratings and a weighted, rule-based scoring system.

**Features**
- Inputs for market demand, growth trend, competition, automation potential, and startup cost pressure
- Validates scoring inputs on a 1–10 scale
- Calculates a normalized score displayed out of 100
- Classifies results as High, Moderate, or Low Potential
- Displays a recommendation based on the score
- Includes an optional notes field and reset button
- Responsive layout for desktop and mobile screens

**Technologies**
- HTML5
- CSS3
- JavaScript (DOM manipulation and event handling)

**How it works**
The analyzer uses a weighted formula. Higher demand, growth, and automation potential improve the score, while higher competition and startup cost pressure reduce it. The score is rule-based; the project does not use a machine-learning model or external AI service.

**Run locally**
1. Download or clone this repository.
2. Open `ai logic base sector analyzer.html` in a modern web browser.
3. Enter values from 1 to 10 and select **Analyze Sector**.

### 2. Interactive Number Guessing Game

A browser-based number guessing game built with HTML, CSS, and JavaScript.

**Features**
- Random number generation between 1 and 20
- Up to five attempts per game
- Feedback indicating whether a guess is too high or too low
- Attempt tracking
- Restart functionality

**Technologies**
- HTML
- CSS
- JavaScript

**How to play**
1. Open the game's HTML file in a browser.
2. Enter a number between 1 and 20.
3. Select **Guess** and follow the hints.
4. Restart to play again.

> The Number Guessing Game source file is not currently included in this repository; this section documents the project represented in the repository's earlier README.

## Learning Focus

These projects provide practice with:
- JavaScript logic and conditional statements
- DOM selection and manipulation
- Form input handling and validation
- Event listeners
- Responsive HTML and CSS layouts
- Translating requirements into working browser-based features
