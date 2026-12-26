# 🃏 Blackjack Game

A classic browser-based Blackjack game built with HTML, CSS, and vanilla JavaScript. 

This project was developed as a guided exercise during Scrimba's **Learn JavaScript** course, where I wrote all the code hands-on to practice and solidify core JavaScript fundamentals.

## ✨ Features

- **Start a New Round:** Deals two random cards and calculates their initial sum.
- **Draw New Cards:** Allows drawing additional cards as long as the player is still in the game and hasn't hit Blackjack.
- **Game State Tracking:** Automatically detects whether the player can keep drawing, has hit **Blackjack (21)**, or is **out of the game (over 21)**.
- **Card Rules:** Face cards (J, Q, K) count as `10`, and Aces count as `11`.
- **Player Info:** Displays the player's name and chip balance on the table.

## 🧠 Concepts Practiced

- **DOM Manipulation:** Selecting elements with `document.getElementById()` and dynamically updating content with `textContent`.
- **Data Structures:** Managing drawn cards with arrays (`push`, indexing) and player data with objects.
- **Control Flow:** Using `if / else if / else` statements, `for` loops, boolean flags (`isAlive`, `hasBlackJack`), and logical operators (`&&`).
- **Randomization:** Generating random card values using `Math.random()` and `Math.floor()`.

## 🛠️ Tech Stack

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla)**
- **Vite** (for local development and bundling)
