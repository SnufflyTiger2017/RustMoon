# Rust Moon

A 3D outlaw shooter that runs in the browser. The whole game is in one file, `index.html`. It needs an internet connection, because the 3D library (three.js) and the fonts load from the web.

## Crews
Skulls, Vipers, Wolves and Ravens. Each has its own outfit, four guns and a knife. People are sculpted in code, with faces, folded cloth and elbows that bend to reach the gun. Bullets only count if they touch the real body, and each body part takes its own share of the damage. Hair is made of strands that swing with physics. Knocked-out people fall as ragdolls with a real skeleton: joints only bend as far as yours do, and a bone breaks only if the landing force is bigger than that bone can take. Press B for X-ray. Blood soaks into clothes with a shader and can be switched off in the menu. Guns are sized from the real things. The ground is drawn by a small shader, with instanced grass, stones and flowers on top. The nearest people are drawn in full detail, and the game lowers that number by itself on slower computers.

## Modes
- **Team Battle:** your crew against its rival, first to 25
- **Gang War:** all four crews at once, first to 20
- **Quick Play:** start with a knife and find guns, including eleven special ones, first to 25
- **Duos:** five pairs, first to 12
- **Commander:** you are an invisible force. Fly over the battle and give a crew orders (1 to 5), click the ground to send them somewhere, or click an enemy to hunt him. Press T to stop time: the world freezes, but you can still fly and give orders. Flank beats Hold, Hold beats Attack, Attack beats Flank. First to 25
- **Christmas:** presents land all over the map. Each one is a point, a surprise gun and some health. Knockouts score too. Snow, lights, festive hats, a Snowball Blaster and a Candy Cane. First to 75
- **Solo:** twelve players, every man for himself, first to 8

## Maps
Rust Yard, Frost Pass, Hill Farm, Night Blocks, Jungle Temple, Train Canyon (keep off the track!), Pirate Beach, Moon Base (low gravity), Comet Harbor (space suits, six space guns, and geysers that throw you into the air) and Tinsel Town (a snowy village). On Train Canyon a steam engine crosses every few seconds, and the health boxes there sit on the rails. Bots find their way with A* on a grid built for each map. The hideout has a gate to each one, plus a shooting range, a gun wall, a jump course, football and a training dummy.

## Controls
| Key | What it does |
|---|---|
| WASD | Move |
| Mouse | Aim, left click to fire, right click to zoom |
| Space / Shift | Jump / sprint |
| R | Reload |
| G | Throw your knife (or right click while holding it). Walk over it to get it back |
| 1 to 5, or wheel | Swap weapon (5 is the knife) |
| V | See yourself |
| Esc | Pause |

## How the code is organised
`index.html` has numbered sections. Most changes start in section 1, where the modes and guns are listed. Maps are lists of hills, boxes and ramps in section 3. A map can have a `theme`, which swaps everyone's clothes, hats and guns.

## Search engines
The page has a `noindex` tag, which asks search engines not to list it. Keep that line when you update the game.
