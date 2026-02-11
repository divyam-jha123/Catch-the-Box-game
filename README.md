#  Catch the Box

A simple browser-based reaction game built with React (CDN). Click the red box as many times as you can before the timer runs out!

## How to Play

1. Open `catch-the-box-game/jsx.html` in your browser
2. Click **Start**
3. Click the red box — it jumps to a random spot each time
4. Score as many clicks as you can in **20 seconds**
5. Try to beat your **high score** (saved locally)

## Features

-  20-second countdown timer (turns red under 5s)
-  Live score counter
-  Persistent high score via localStorage
-  Play Again on game over

## Tech Stack

-  React 18 (via CDN, no build step)
-  Babel standalone for JSX transpiling
-  Plain HTML / CSS / JS

## Run Locally

No install needed. Just open the HTML file:

```bash
open catch-the-box-game/jsx.html
```

Or double-click the file in Finder.

## Project Structure

```
catch-the-box-game/
└── jsx.html      # Full game (HTML + CSS + React component)
```
