Minesweeper bot

Minesweeper Expert: `python minesweeper_bot.py -r E:\Desktop\Msweeper\Animate`

![Example1](./Expert.gif)

What it does?

  The bot plays any difficulty of the Classic Minesweeper.

How it does it?

  The playing space is identified by the position of the Minesweeper window and by selectively picking pixels from the window's image data it identifies the state of and the values inside the minefield cells enabling it to read. After the first read and no pocket of information is found it explores for one during which will reset the minefield upon uncovering a mine. Once a pocket is found the logic starts off simple, solving with the information of and around a single cell. When not enough implores nearby cells and solves those not within their combined influence. When lacking the necissary information it randomly explores for more.

How to run?

- Open the classic minesweeper.
- From the command prompt working in the bot's directory enter `python minesweeper_bot.py`.

Optional commandline arguments.

- -d display: Exits with a commandline print of the bot's vision of the minefield.
- -f flag: Flag the mines instead of avoiding them.
- -r record: Save the window captures it is using to read to the specified existing directory.
- -p pause: Pause between actions effectivly slowing it down to allow a person to see what's happening.

Minesweeper Height `9`, Width `16`, Mines `36`: `python minesweeper_bot.py -f -r E:\Desktop\Msweeper -p 1/16`

![Example2](./Custom.gif)

External feature.

- [[Join recorded images into an animated gif.](wiki_animate)]
