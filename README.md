# Ube Uprising

**Play: https://neogio73.github.io/ube-uprising/**

A 3D Filipino food fight that runs in a web browser (three.js). Twelve dishes brawl on a table, a
jeepney roof and a giant halo-halo bowl. Every hit raises the rival's damage percentage, and the
higher it is, the farther they fly. Knock them off the edge three times to win.

## Fighters

| Dish | Special move | What it does |
|---|---|---|
| Ube Halaya | Halaya quake | Leaps up and slams down in a wave of sticky jam |
| Lumpia | Crispy cyclone | Spins across the table with both sticks out |
| Lechon | Crackling charge | Bulldozes in a straight line |
| Balut | Baluuut! | A street vendor's call that pushes everything back |
| Halo-Halo | Brain freeze | Freezes anyone nearby |
| Calamansi | Sour burst | Sprays juice that slows rivals, and turns ube pink |
| Kwek-Kwek | Tusok-tusok | A blur of skewer jabs |
| Leche Flan | Caramel crash | Surfs in on a wave of caramel |
| Sisig | Sizzle storm | The hot plate erupts, and rivals keep burning after |
| Bibingka | Gulong-gulong | Rolls right over the rival, then comes back |
| Bangus | Fish slap | Flops across the table, slapping on every bounce |
| Buko Pandan | Coconut rain | Coconuts drop on the rival, and the last one is huge |

They all fight with arnis sticks and a giant tsinelas (flip-flop).

## Arenas

| Arena | Watch out for |
|---|---|
| Fiesta table | A giant fork |
| Jeepney roof | Sudden brakes and potholes |
| Halo-halo bowl | Slippery ice and a giant spoon |

## Modes

- **Fiesta run:** seven rivals, each one tougher, with ube waiting at the end (unless you play as ube).
- **Quick match:** choose your rival, the arena and one of three difficulty levels.
- **Two players:** share one keyboard, or use gamepads.

## Controls

| | One player | Two players: P1 | Two players: P2 | Gamepad |
|---|---|---|---|---|
| Move | WASD or arrows | WASD | Arrows | Left stick |
| Hit | J | F | J | Square / X |
| Smash (hold to charge) | K | G | K | Triangle / Y |
| Special (full bar) | L | H | L | R1 or R2 |
| Jump (twice in the air) | Space | Space or R | I | Cross / A |
| Dodge | Shift | Left Shift or T | U or Right Shift | Circle / B |
| Pause | Esc or P | Esc or P | Esc or P | Options / Start |

On a phone or tablet, the game shows a stick and buttons on the screen.

## How it is built

Everything is in `index.html`, with no build step. The models, textures, music and sound effects
are all made in code, so there are no asset files. three.js (r170) loads from jsDelivr and the
fonts from Google Fonts, so the game needs an internet connection and a browser with WebGL 2.
It lowers its own picture quality on slower computers.

To run it locally, serve the folder with any web server, for example `python3 -m http.server`.

## Credits

Inspired by [Yum Cha Rumble](https://arcade.goldy.xyz/games/yum-cha-rumble/), a dim sum fighting
game on Goldy Arcade. The characters, arenas, code and sound here are original.

MIT License. See [LICENSE](LICENSE).
