Animate Bot Recordings Plug-in

Join bot recordings into animated gif images.

####Requires####

- **Gimp**: <http://www.gimp.org/downloads/>
- **Python-Gimp support**: [For Windows](http://www.gimpusers.com/tutorials/install-python-for-gimp-2-6-windows) or Virtualize/Duel-Boot Linux (usually comes suported).

Place the `animate_bot_recording.py` in gimp plug-ins directory: Linux '~/.gimp-2.8/plug-ins/' or Windows 'C:\\Users\Username\\.gimp-2.8\\plug-ins\\'

####Run####

- Within the gimp Menu "File/Create/animate bot recording..."** which brings up a nice dialog box for the arguments.
- Otherwise from the commandline/terminal: `gimp -i -b '(python-fu-animate-bot-recording RUN-NONINTERACTIVE "/home/jonathan/Pictures/Msweeper/Animate" "Expert.gif" 1 5 1)' -b '(gimp-quit 1)'`

####Required Arguments####

- Directory contianing the images to join.
- Save the created file as.
- Type of Delay:
  - 0: Replay - Relative to their capture.
  - 1: Fixed - Absolute frames per second.
- Delay: 0.1 through 10
  - <1 increases while >1 decreases playback speed if **Type of Delay** is Replay .
  - The frames per second if **Type of Delay**k is Fixed .
- Loop the image.
