
**Name:**GANZA KHAMILLA
**LIVE NETLIFY LINK**:pixelsurvivor-game.netlify.app
**GitHub Repository:**https://github.com/khamillaganza/pixelgame.git
---

## Game Overview

PixelSurvivor is a browser-based survival game built with Vue 3 and Vite. The player controls a character inside the board and dodges falling hazards. Score increases each second, while difficulty grows over time.

## Interaction Model

I chose **keyboard arrow controls** because they are easy to learn and familiar for most players. This keeps the game simple and accessible for a non-technical audience at a youth coding camp.

## Features

- Score, timer, and health update live
- Random hazard spawn positions using `Math.random()`
- Difficulty scaling every 10 points
- Game over overlay with final score and restart button
- High score tracker stored in Vue state
- SASS styling with variables, nesting, and a mixin

## How to Play

1. Click the game board to focus it.
2. Use arrow keys to move the player.
3. Dodge falling hazards.
4. Survive as long as you can.

## Deployment

1. Run `npm run build`
2. Deploy the `dist/` folder to Netlify
3. Configure the Netlify build command as `npm run build`
4. Publish the site and copy the live URL

## Challenge

I had to make the keyboard controls responsive and easy to use. I solved this by focusing the board automatically and using a simple arrow-key handler in the component, so the player can start moving immediately.

---


