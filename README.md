# Lights Out

Lights Out is a board of lights. Pressing one flips it and the lights beside it (above, below, left and right); the goal is to turn every light off.

1. Go here: https://bracketdash.github.io/lights-out/
2. Pick the board size, from 3 × 3 to 9 × 9 (the classic game is 5 × 5).
3. With *Play* picked, press lights the way the game does. There's a puzzle ready when you first open it, and **random puzzle** makes another, as does picking a size. Each is made from random presses, so it can always be solved.
4. Have a puzzle from somewhere else? Switch to *Set up* and tap lights to turn them on or off one at a time.
5. The lights to press get a ring and a dot, and the bar says how many. Turn off **Show hints** to work it out yourself. The order doesn't matter. If the board can't be cleared, the bar turns red.
6. The marks update after every press, so you can play along: press a marked light and its mark goes away. Press an unmarked one and the marks change to fit.

Undo goes back a step, All off turns every light off, and the board is saved in your browser.

## How it works

Pressing a light twice is the same as not pressing it, and the order of presses doesn't matter, so an answer is just which lights to press once. Each light ends up flipped once for every press on it or beside it, and it needs to flip an odd number of times if it's on and an even number if it's off. That's one equation per light, in sums where 1 + 1 makes 0, and the solver works them out the way you'd solve equations by hand: one unknown at a time, taking it out of all the others.

On some sizes that leaves a few presses free (two on 5 × 5, eight on 9 × 9): any choice of them gives an answer. The solver tries every choice and shows the answer with the fewest presses. On those same sizes, some boards can't be cleared at all (a lone corner light on 5 × 5, for one), and the solver says so. On 3 × 3, 6 × 6, 7 × 7 and 8 × 8 every board can be cleared, in exactly one way.

## Built with

[Playset](https://bracketdash.github.io/playset/) draws the page: its stylesheet, the status bar, the help window and the light / dark / system switch. Its utils plugin saves the board with its Undo steps, finds the lights beside each one, moves between lights with the arrow keys and shuffles the presses for a random puzzle. All of it loads from jsDelivr, so the folder is just the page, `app.js` (the page's code), `solver.js` (the rules and the solver) and `styles.css`. Open `index.html` straight from disk, or see it live.

Tests: `npm install`, then `npm test`. `tests/solver.test.js` checks the presses, and the solver against trying every set of presses on 2 × 2, 3 × 3 and 4 × 4 (the fewest presses for every board, and how many sets of presses clear it), 300 boards on 5 × 5, and boards of every size. `tests/page.test.js` checks that `index.html` asks for the newest copy of each file. Run `npm run stamp` after changing one, so nobody's browser mixes the new page with an old file it had saved.
