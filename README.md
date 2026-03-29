# Tamagotchi P1 Clone

A faithful clone of the original 1996 Bandai Tamagotchi P1 virtual pet, built as a single HTML file with no dependencies. Designed for mobile webviews but works in any modern browser.

## Features

- **100% offline** -- single `index.html`, no server or dependencies required
- **Pixel art LCD screen** -- 32x16 canvas with classic green LCD aesthetic
- **Full life cycle** -- Egg > Baby > Child > Teen > Adult (+ secret Oyajitchi)
- **All original mechanics** -- hunger, happiness, discipline, weight, age, care mistakes
- **6 adult evolutions** -- Mametchi, Ginjirotchi, Maskutchi, Kuchipatchi, Nyorotchi, Tarakotchi
- **Mini-game** -- 5-round left/right guessing game
- **Real-time gameplay** -- stats decay, pet sleeps/wakes on a real clock
- **Persistent state** -- auto-saves to localStorage, survives browser restarts
- **Offline catch-up** -- calculates missed time when you return
- **Touch-friendly UI** -- large tap targets, toast notifications, visual button states
- **Sound effects** -- Web Audio API square-wave beeps (with mute toggle)
- **Optional AI dialogue** -- connect an OpenAI API key for personality-driven pet speech

## Quick Start

Open `index.html` in a browser. That's it.

```
open index.html
```

An egg appears and hatches in ~5 minutes. Care for your pet using the touch buttons below the screen.

## Controls

| Button | Action |
|--------|--------|
| Feed | Choose Meal (+1 hunger, +1 weight) or Snack (+1 happy, +2 weight) |
| Light | Toggle light on/off for bedtime |
| Play | 5-round left/right guessing game. Win 3+ rounds for +1 happy |
| Heal | Give medicine when sick (skull icon visible) |
| Clean | Remove poop from the screen |
| Stats | View age, weight, hunger, happiness, discipline |
| Scold | Discipline a misbehaving pet (+25% discipline) |
| Sound | Toggle sound on/off |

## Evolution Tree

```
Egg (5 min)
 |
Babytchi (1 hr)
 |
Marutchi (24 hr)
 |
 +-- 0-1 care mistakes --> Tamatchi
 |     |-- discipline 100% + low mistakes --> Mametchi (best)
 |     |-- discipline 75%  --> Ginjirotchi
 |     |-- discipline 50%  --> Maskutchi
 |     |-- discipline 50%  --> Kuchipatchi
 |     |-- discipline 25%  --> Nyorotchi
 |     +-- discipline <25% --> Tarakotchi (worst)
 |
 +-- 2+ care mistakes --> Kuchitamatchi
       |-- discipline 75%  --> Kuchipatchi
       |-- discipline 50%  --> Nyorotchi
       +-- discipline <50% --> Tarakotchi

Secret: Maskutchi + 100% discipline + age 10+ --> Oyajitchi
```

## Game Mechanics

**Stats decay in real time:**
- Hunger: -1 heart per ~60 min (baby: 30 min)
- Happiness: -1 heart per ~60-70 min
- Poop: every ~3 hours (baby: 15 min)

**Sleep schedule (based on life stage):**
- Child: 8 PM - 9 AM
- Teen: 9 PM - 9 AM
- Adult: 10 PM - 9 AM

**Care mistakes:** When the attention bar blinks, you have 15 minutes to respond. Ignoring it counts as a care mistake, which affects evolution and can cause death (5 mistakes for adults).

**Death:** From too many care mistakes or reaching age 25. Tap "New Egg" to restart.

## OpenAI Integration

Tap the gear icon to open settings and enter an OpenAI API key. When set:

- Your pet speaks with a personality matching its character
- Dialogue appears in a speech bubble below the device
- Uses `gpt-4o-mini` for cost efficiency
- Key is stored in localStorage (local only)
- Completely optional -- the game works identically without it

## Tech Stack

- HTML5 + CSS3 + vanilla JavaScript
- Canvas API for pixel rendering
- Web Audio API for sound
- localStorage for persistence
- Zero external dependencies

## License

MIT
