# DRAGONFORGE v0.8 — Hero Forge & Inventory Foundation

This is the next browser prototype slice built on the v0.7 frontier combat prototype.

## Newly added
- Hero creation flow with a name, four races (Human, Elf, Dwarf, Dragonborn), four classes (Warrior, Wizard, Rogue, Cleric), and selectable background.
- Starter inventory panel with a frontier weapon, armor, healing potion and Gloomling essence material.
- Gloomling defeats add essence to the inventory.
- Inventory opens with the BAG button or I key.
- Hero details and inventory are included in local browser save data.
- Existing frontier movement, combat, block, dodge, potion and camera systems retained.

## Controls
- Desktop: WASD move, drag mouse to look, Space/click attack, Q skill, F guard, Shift dodge, H potion, I inventory, V camera, E interact, P save.
- Touch: movement pad and on-screen action buttons.

## Honest status
- This is a foundation, not the complete character creator: detailed face/body sliders, race-specific abilities, voice selection, equipment swapping, and full class skill trees remain future work.
- The inventory is currently a display and loot-count foundation; item use, trading, crafting and equipment stats are not complete.
- Browser and Android device gameplay testing has not yet been completed.
- The full world, dragon companion system, AI Dungeon Master, kingdom building, heroes, armies, territory warfare and multiplayer remain on the master roadmap.

## Run
Serve this folder through a static web server and open index.html. Three.js loads from jsDelivr, so an internet connection is required.
