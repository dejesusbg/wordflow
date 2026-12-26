<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="wordflow bot">
  </picture>
</h1>

<p align="center"><b>It plays WordFlow for you.</b><br>A small script that finds words and taps the letters.</p>

<p align="center">
  <img src="example.png" width="260" alt="A game of WordFlow with 120 points and 38 seconds left. The words so far: cat, tree, eir, ram, means.">
</p>


[WordFlow](https://mewtru.com/wordflow) is a word game by [@mewtru](https://www.instagram.com/mewtru). You have a minute to make words, and each one
starts with the last letter of the one before. This script plays it by itself, one word every 3 seconds.

I made it out of curiosity. The game is more fun without it, so play it yourself first.

## What it does

- Reads the letters on the screen.
- Looks for a word in the TWL06 Scrabble list, which has about 178,000.
- Taps the letters and submits it.
- Asks for new letters when it can't find anything.

## How to use it

You need a computer, and a browser like Chrome.

1. Open the [list of words](https://scrabutility.com/TWL06.txt). Select it all and copy it.
2. Open [WordFlow](https://mewtru.com/wordflow), and press F12 (⌥⌘J in Chrome on a Mac). Go to **Console**.
3. Paste everything in [`wf-bot.js`](wf-bot.js), and press Enter.
4. Write this, with the list you copied between the two `` ` ``. Don't press Enter yet:

   ```js
   const game = new WordFlow();
   game.validWords = new Set(`PASTE THE WORDS HERE`.split(/\s+/));
   ```

5. Press Enter, and click **Start** in the game.
6. Write `game.play()`, and press Enter.

To stop it, reload the page.

## Is it safe?

- It only runs in that tab, and it's gone when you close it.
- Don't paste code you don't understand in the console. This one is [about 70 lines](wf-bot.js), so you can read it first.

## Questions

**Why do I have to copy the words?** `start()` used to download them, through a free service that has closed. Copying them does the same.

**Chrome doesn't let me paste.** It's protecting you. It tells you what to type to allow it.

**Why does it play short words?** It uses the first one it finds, not the best one.

**It stopped working.** It looks for the buttons by how they're written in the page, so it breaks if the game changes.

## Want to help?

Making it look for the longest word would be a great first change. [Open an issue](https://github.com/dejesusbg/wordflow-bot/issues) or send a pull request.

[MIT license](LICENSE)
