# Dragonforge v0.7 — Frontier Combat Slice

This is a new browser-playable systems slice in the dedicated DRAGONFORGE repository. It does not overwrite or claim to replace the earlier v0.5 artifact.

## Run
Serve this folder from a local/static web server and open `index.html`. The page imports Three.js from jsDelivr, so an internet connection is required.

## Included in this slice
- 3D meadow frontier, scattered trees and Brackenfall cottages.
- Third-person follow camera and first-person camera toggle.
- Desktop keyboard movement and mouse-look.
- Touch movement pad and on-screen action buttons.
- Three Gloomling enemies with chase behavior and close-range damage.
- Melee attack and area skill with cooldown.
- Guard stance that reduces incoming enemy damage.
- Directional dodge with a short invulnerability window.
- Three-use healing potion that restores health.
- XP, level-up, health and a small frontier objective.
- Local browser save/restore using localStorage.

## Controls
- Desktop: WASD move, drag mouse to look, Space/click attack, Q skill, F guard toggle, Shift dodge, H potion, V camera, E interact, P save.
- Touch: left movement pad; right-side Attack, Skill, Camera, Save, Block, Dodge and Potion buttons.
- The first menu has an Enter Eldoria button.

## Known limitations
- Early prototype only; no full test pass on Android or PC has been completed.
- No server-side/cloud saves; browser localStorage is device/browser-specific.
- Character creator, full inventory, dialogue system, dragon systems, kingdom systems, heroes, troops, multiplayer and AI Dungeon Master remain planned.
- Health currently decreases on enemy contact; a complete death/recovery loop is not implemented.
- This prototype is a vertical-slice foundation, not the full game.

## Next engineering targets
1. Add a proper player state and save schema with versioning.
2. Add attack animation, damage feedback, dodge/block and class-specific skills.
3. Implement NPC interaction and quest state as reusable systems.
4. Add inventory/equipment and character creator.
5. Add terrain chunks, region streaming and exploration map.
