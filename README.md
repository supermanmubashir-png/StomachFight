# STOMACH FIGHT

A single-player 2D browser arcade game starring Bilal, with a 200-level campaign.

## Campaign
- 200 levels with progressively increasing enemy difficulty.
- Four boss battles at levels 50, 100, 150 and 200.
- Boss encounters have changing phases; the level 200 final boss has four phases.
- Bosses cannot be defeated by a single Belly Drop.
- Story introduction, boss entrance scenes, level victory scenes and a final city celebration.

## Combat
- Belly-only attacks, two normal stomach attacks and a Belly Drop ultimate.
- Consecutive successful attacks build combos; combo rewards increase at 2x, 5x and 10x.
- Getting hit or waiting too long resets the combo.
- Cartoon moo and impact/cracking rumble effects are synthesized directly in JavaScript with Web Audio. No MP3 files or external audio downloads are required.
- Belly Drop includes a screen shake and device vibration where supported.

## Progress and rewards
- Automatic local save for unlocked levels, completed levels, coins, burger inventory, key bindings, costumes and boss victories.
- Refreshing the game keeps saved progress.
- Two burger pickups per level; collected burgers are stored and used with E.
- Coin rewards, destructible crates/barrels/signs and bonus coins.
- Costume shop with unlockable outfits and saved equipped costume.
- Boss gallery with encounter and victory records.
- Achievement gallery with saved milestones for combos, arena destruction and boss victories.
- Continue and confirmed New Game options.
- Secret level-unlock code: `hack1879`.

## Arenas and controls
- Ten changing arena themes, detailed layered city backgrounds and dynamic day/night.
- Crowd reactions to combos, Belly Drop impacts, boss entrances and victories.
- Keyboard, mouse remapping and mobile touch controls.
- Default controls: WASD move, Shift run, Space jump, Ctrl dodge, J/K attacks, L Belly Drop, E use burger.
- Keyboard hints appear at the edges during gameplay; they adapt away on smaller screens.
- Fullscreen is requested after a player action where supported.

## PWA files
Keep `index.html`, `manifest.json`, `sw.js`, `icon.png`, and the existing `bilal-face.png` together in the repository root. `Billu.png` is used for the final celebration if present.

## Credits
STOMACH FIGHT — Created by Mubashir.
