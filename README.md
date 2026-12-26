# Consecutive

A rummy-style card game for one player against up to seven computer opponents. It is similar to contract rummy.

## Play it

Open `index.html` in a web browser. The game is a single file with no installation or build step. The two PNG files are its icon, and `sw.js` keeps the Home Screen copy up to date and playable offline.

To play from a link with GitHub Pages:

1. Keep all the files at the top level of the repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two, the game is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

To put it on an iPhone Home Screen, open your link in Safari, tap **Share**, then **Add to Home Screen**. Updates arrive when you open the game while online, so there is no need to remove the icon.

## The seven hands

| Hand | What you need to lay down |
|---|---|
| 1 | 2 sets |
| 2 | 1 set, 1 run |
| 3 | 2 runs |
| 4 | 3 sets |
| 5 | 2 sets, 1 run |
| 6 | 2 runs, 1 set |
| 7 | 3 runs |

Lowest total score after seven hands wins.

## Rules

- A **set** is 3 or more cards of one rank. A **run** is 4 or more in a row in one suit.
- **2s are wild**, with no limit, but a set or run needs at least one card that is not a 2. In its own suit, a 2 can also be a natural 2 (A-2-3-4 or 2-3-4-5).
- Aces are high or low. Runs do not wrap around.
- Everyone gets 11 cards each hand. Two decks for 3 to 5 players, three decks for 6 to 8.
- On your turn, draw from the deck or take the discard, then end by discarding. Once you have laid down, you draw from the deck only.
- **Buying:** if the player whose turn it is passes on the discard, others may buy it and take a penalty card. This happens before that player draws; once they have drawn, nobody can buy. You get 3 buys per hand, one card at a time, on any player's turn, and none after you lay down. Hand 7 cannot be done without buying, since three runs take 12 cards plus a discard.
- After laying down you can play cards on any set or run on the table. A real card can replace a 2 in a run.
- To go out, end with a discard. The discard cannot be a 2 on the turn you lay down or go out.

## Points left in your hand

| Card | Points |
|---|---|
| 3 to 9 | 5 |
| 10 to K | 10 |
| Ace | 15 |
| 2 | 20 |

## Saving

Your name, colors and the current game are saved in your browser. Tap the pause button at the top to stop. Pausing or closing the game keeps your cards and your turn, and **Resume** picks up where you left off.
