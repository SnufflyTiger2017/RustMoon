# Rust Moon

A 3D outlaw shooter that runs in the browser. The whole game is in one file, `index.html`. It needs an internet connection, because the 3D library (three.js) and the fonts load from the web.

## Modes
- **Team Battle:** Skulls against Vipers, first team to 25
- **Quick Play:** start with a knife and find guns, including six special ones
- **Duos:** five pairs, first to 12
- **Solo:** every man for himself, first to 8

The hideout has gates to four maps, a shooting range, a gun wall, a jump course, football and a training dummy.

## Controls
| Key | What it does |
|---|---|
| WASD | Move |
| Mouse | Aim, left click to fire, right click to zoom |
| Space / Shift | Jump / sprint |
| R | Reload |
| 1 to 5, or wheel | Swap weapon (5 is the knife) |
| V | See yourself |
| Esc | Pause |

## How the code is organised
`index.html` has numbered sections. Most changes start in section 1, where the modes and guns are listed.

## Search engines
The page has a `noindex` tag, which asks search engines not to list it. Keep that line when you update the game.
