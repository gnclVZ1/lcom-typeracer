# LCOM Typeracer

A typing game for the Minix 3 operating system, written in C. You get a sentence and have to type
it, word by word, before the time runs out. There is no graphics or input library underneath: the
game talks to the timer, the keyboard, the mouse and the graphics card itself.

![Menu, a round in progress, the results and the game over screen](docs/screens.png)

This is the group project of Computer Laboratory (LCOM), L.EIC, FEUP, 2024/25.

## How to play

| Mode | Time | Sentence |
| --- | --- | --- |
| Easy | 30 seconds | One short sentence in lower case |
| Hard | 45 seconds | A longer text with capitals and punctuation |

- In the menu, click an option with the mouse, or use the up and down arrows and Enter. Esc quits.
- Type a word and press Space to check it. It turns green if it is right and red if it is wrong.
- Backspace deletes a letter. Capital letters use Caps Lock, and `!` and `?` need Shift.
- The score is the number of correct words times the seconds left. It is multiplied by five when
  the text has more than 35 words.

## Run it

You need the Minix 3 virtual machine used in the course, which includes the LCOM Framework (LCF).
Put the contents of `src` in `/home/lcom/labs/proj/src` and, inside Minix, run:

```bash
cd /home/lcom/labs/proj/src
make
lcom_run proj
```

## How it works

| Device | How the game uses it |
| --- | --- |
| Timer (i8254) | Interrupts at 60 Hz, which count the seconds and refresh the screen |
| Keyboard (i8042) | Interrupts for each key, with the scancodes turned into letters |
| Mouse (i8042) | Interrupts for each byte. Three bytes make a packet, which moves the cursor and gives the state of the buttons |
| Graphics card (VBE) | Mode 0x105, 1024x768 with 256 colours. Everything is drawn in a second buffer and copied to video memory on each timer interrupt |

| Path | What is in it |
| --- | --- |
| `src/main.c` | Sets up the devices and switches between menu, game and exit |
| `src/Modules` | Device drivers, the menu and game states, and the letters as XPM images |
| `src/controller` | Menu options, sentences, word checking and the game loop |
| `src/view` | Drawing of text, answers and results |

## Known limits

- During a round the mouse only moves the cursor.
- Two of the ten hard sentences have a word that cannot be typed, because the game does not read
  the apostrophe and the colon.
- Easy mode is checked as strictly as hard mode, including commas and full stops.
- Leaving a round with Esc can show either the results or the game over screen.

The pictures above were made by running this code outside Minix, with simulated devices.

## Authors

- [gnclVZ1](https://github.com/gnclVZ1)
- [joseferreira02](https://github.com/joseferreira02)
- [RodolfoF31](https://github.com/RodolfoF31)
- Mário

The mouse cursor was started in separate branches during the course and joined to the game later.
The version without it, with the full commit history, is in
[RodolfoF31/FEUP_LCOM](https://github.com/RodolfoF31/FEUP_LCOM).
