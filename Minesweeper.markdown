Minesweeper bot

What it does?

  The bot plays any difficulty of the Classic Minesweeper.

Minesweeper Expert: `python minesweeper_bot.py -r E:\Desktop\Msweeper\Animate`

![Example1](expert.gif)


How it does it?

  The playing space is identified by the position of the Minesweeper window, and by selectively picking pixels from the window's image data it identifies the state of and the values inside the minefield cells enabling it to read. After the first read and no pocket of information is found it explores for one. During this initial exploration if a mine is uncovered the board is reset and the search continues. Once a pocket is found the logic starts off simple, solving around a single cell by the difference the cell's value and the count of adjacent covered or flagged cells. It will implores nearby cells and solves those not within their combined influence. When lacking the necessary information it randomly explores for more.

How to run?

- Open the classic minesweeper.
- From the command prompt working in the bot's directory enter `python minesweeper_bot.py`.

Optional commandline arguments.

- -d display: Exits with a commandline print of the bot's vision of the minefield.
- -f flag: Flag the mines instead of avoiding them.
- -r record: Save the window captures it is using to read to the specified existing directory.
- -p pause: Pause between actions effectively slowing it down to allow a person to see what's happening.

Minesweeper Height `9`, Width `16`, Mines `36`: `python minesweeper_bot.py -f -r E:\Desktop\Msweeper -p 1/16`

![Example2](custom.gif)

External feature.

- [[Join recorded images into an animated gif|Animate]].
