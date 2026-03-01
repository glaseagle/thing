# thing

A little terminal pet that lives in your shell.

You boot it up, it shows up — a small ASCII creature that reacts to what you're doing. Leave it idle too long and it falls asleep. Type fast and it gets excited. Close the terminal and it remembers how long you were gone.

## what it does

- Spawns a small ASCII animal in a corner of your terminal
- Reacts to keyboard activity, idle time, and system load
- Has moods: sleepy, curious, hyper, chill
- Remembers state between sessions (how long you were gone, last mood, name you gave it)
- No internet, no accounts, just a thing that lives on your computer

## planned stack

- Python (no dependencies if possible)
- `curses` for terminal rendering
- `pickle` or `json` for persisting state
- maybe a tiny config file for choosing your creature

## creatures (planned)

```
  /\_/\       .--.       ^..^
 ( o.o )     |o_o |     (oo )~
  > ^ <       |:_/ |     /|  |\
```

## why

Because computers feel empty. This is a small thing that makes them feel less empty.

## status

just started. readme first.
