# ASCII Arena

Endless click-duel arena shooter rendered as ASCII art — a three.js scene piped through an ASCII post-process shader.

**Play:** https://asciiarena.vercel.app

## How it plays
- Over-the-shoulder camera, mouse look (pointer lock), click to shoot.
- Phones/tablets (landscape): swipe the left half to look and aim, tap the right half to shoot.
- Auto-pauses when you switch tabs or windows; game-over screen shows your peak clicks/s.
- Duels are decided by click speed: your clicks/s × gun fire rate vs. the enemy's.
- Endless waves with scaling enemies and a boss every 5th wave.
- Gun upgrades every 10 kills: Common → Uncommon → Rare → Epic → Legendary → Mythic → Cosmic → …
- 4 champions (Ranger, Ronin, Mech, Outlaw), 3 maps (Forest, Desert, Aurora).
- Black & White mode (only guns, bullets and aura stay colored) or Full Color.
- Synthesized SFX + chiptune music — press **M** to mute.

## Run locally
Single file, no build step:

```sh
npx serve .
```

Then open the printed URL (or just open `index.html`).

## Stack
three.js + vanilla JS, deployed on Vercel (auto-deploys on push).
