## Pitch

Instead of using a pad of paper and a calculator every time, I propose a simple score keeping website with the ability to handle simple score calculations as well for some of the most common games. 

## Summary of Features

- Allow tracking of multiple games
- Keep track of the score of each player
- Allow the scorekeeper to enter a score for each round, which can be positive or negative
- The input can handle math symbols, like "18+5" or "20x3" so the user doesn't have to swap back and forth between the calculator app
- Score is kept per-round, so that you can go back and edit the score from a specific round, in case of a mistake
- Have a "Game finished" button, where a pop-up will tell you who won

## Possible Architectures 

Since data is only kept game-to-game, there is no need for a backend database. Therefore this can all be front end.