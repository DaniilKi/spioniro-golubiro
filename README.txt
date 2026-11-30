SPIONIRO GOLUBIRO - Baba ultimate pigeon replacement
Version 1.6.0 (2026-11-30)   Built against Deadlock build 27020837

WHAT IT DOES
Enemies turned into pigeons by Baba's ultimate become Spioniro Golubiro:
a pigeon in a spy fedora, black square sunglasses and a tan trench coat
with a camera.
It replaces one model and its textures:
  models/heroes_wip/baba/baba_pigeon_transform.vmdl_c
  models/heroes_wip/baba/materials/baba_pigeon_transform_{color,rough,ao}_*.vtex_c
Since 1.3.0 the pigeon Baba carries on her bench wears the same outfit.
Since 1.4.0 it wears its sunglasses low on the beak, so its own eyes stay visible.
Since 1.5.0 its coat is a proper trench coat: sleeves, notched lapels, tall collar, belt with a buckle.
Since 1.6.0 it has a bigger, hooked beak that carries the sunglasses; its eyes look over the frame.
That pigeon is part of Baba's own hero model, so the mod also replaces:
  models/heroes_wip/baba/baba.vmdl_c         (only the 8 pigeon meshes change)
  models/heroes_wip/baba/materials/baba_pidge_{color,ao}_*.vtex_c
Animations, hitboxes, physics, sounds and gameplay data are not touched.
Client-side only: only you see it.

INSTALL WITH DEADLOCK MOD MANAGER (recommended)
Use My Mods > Add Local Mod. Do NOT open the VPK in the manager's Foundry:
Foundry sorts mods by folder, so it labels this one a "Baba" skin and shows
the pigeon as Baba's body. That is only its preview. The mod holds no Baba
hero file; in game only the hexed-enemy pigeon changes.
1. Open Deadlock Mod Manager > My Mods > Add Local Mod.
2. Pick this zip (or pak01_dir.vpk), give it a name, add, then enable it.

MANUAL INSTALL
1. Copy pak01_dir.vpk to  <Deadlock>\game\citadel\addons\
2. If a pakNN_dir.vpk with that number already exists there, rename this
   one to a free number, e.g. pak22_dir.vpk.
3. gameinfo.gi must contain the line  Game citadel/addons  in SearchPaths
   (Deadlock Mod Manager adds it for you).

UNINSTALL
Disable or remove it in Deadlock Mod Manager, or delete the VPK from addons.

CONFLICTS
Any Baba hero skin replaces baba.vmdl_c too: use one or the other.
A game update that changes Baba's model needs a rebuilt version of this mod;
if Baba looks broken after an update, disable the mod.
Any other mod that replaces Baba's transform pigeon (for example
"Steamhappy as Baba's ULT Pigeon" or "Feed The Babas") uses the same file.
Enable only one of them.

KNOWN LIMITS (read this)
- This version was checked with offline tools (Source 2 Viewer decodes the
  model, skeleton, animations and textures without errors) and by rendering
  the flap animation in Blender. It has NOT yet been confirmed inside the
  running game. If the pigeon looks wrong or the game complains, disable
  the mod; nothing else is changed.
- The hat rises about 8% above the original model height; if it ever
  flickers at the screen edge, report it.
- The wings fold across the body on a few frames of the flap, exactly as the
  original pigeon's do. The thighs can brush the coat hem while flapping.
- Textures are 2048 px (the original is 4096 px).
- A game update that changes this model can break the mod. Use at your own risk.
