# 🍳 Short Order

A cozy incremental game about cooking food and serving it to hungry customers.
No build step, no dependencies — just open `index.html` in a browser and play.

## How to play

1. **Cook** — smash the big Cook button to plate up dishes.
2. **Serve** — ring the bell to call in customers (they also wander in on their
   own). Every waiting customer eats the fanciest dish on the counter and pays
   for it.
3. **Grow** — spend your earnings:
   - **Menu & Staff** — unlock better recipes (toast → ramen → sushi → wagyu →
     ✨ ambrosia) and hire cooks who prepare them automatically.
   - **Upgrades** — cook more per click, speed up your kitchen, run marketing
     to attract customers, add tables so nobody walks away, and charm your way
     to bigger tips.
4. **Prestige** — once the restaurant has earned enough, sell it and reopen
   with **Michelin stars**. Each star permanently boosts all earnings by +25%.

The game autosaves to `localStorage` every 10 seconds and grants offline
progress (up to 8 hours) when you come back.

## Running locally

```sh
# any of these work
open index.html
python3 -m http.server   # then visit http://localhost:8000
```

## Design notes

- Single-file vanilla HTML/CSS/JS (`index.html`), ~10 ticks per second game loop.
- The core tension: **kitchen output** vs **customer arrivals**. Dishes pile up
  with no one to eat them, or customers pile up with nothing to serve —
  balancing the two is the game.
- Customers always eat the most expensive dish available, so old cheap
  inventory never blocks your fancy new menu.
