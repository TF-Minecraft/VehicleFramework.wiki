# Free pack

The free pack is the models, sounds, and configs for a server that is not using the TFMC item set. Download it from the [Free pack V3 release](https://github.com/TF-Minecraft/VehicleFramework/releases/tag/free-pack-v3). It is not a plugin jar. Install VehicleFramework first, then follow `INSTALLATION.txt` in the zip.

The plugin jar stays on the versioned releases, currently separate from this pack.

## What is in it

- Monoplane, wooden cart, gunboat, cloudskimmer, simple locomotive, field artillery, and passenger car. Faction skins are not included.
- Sounds, including the plane engine and the guns, and iron-nugget icons for cannonballs, bullets, bombs, arcane fuel, the repair tool, and the paint bucket.
- ItemsAdder track pieces (small, medium, large), the railroad switch, and the layer, remover, junction, and recorder items.

Trains need ItemsAdder. The other vehicles need ModelEngine, ProtocolLib, TLibs, and NBTAPI. MMOItems is not required.

## Install

1. Merge `Resource Pack/vehicleframework/resourcepack/assets` into `plugins/ModelEngine/resource pack/assets`, then `/meg reload` and send players the pack.
2. Copy `Drag & Drop/Models` into `plugins/ModelEngine/blueprints/` and run `/meg reload` again.
3. Copy `Drag & Drop/Configs` into `plugins/VehicleFramework/`. That replaces `config.yml`, `fuel.yml`, and `trains.yml` if they already exist. Then `/vf reload`.
4. For trains, copy `Drag & Drop/ItemsAdder/contents/vehicleframework` to `plugins/ItemsAdder/contents/vehicleframework`, run `/iazip`, and apply that pack too.

`/vf spawn monoplane` (and the other ids) needs `vehicleframework.spawn` or `vf.admin`. The locomotive burns coal blocks. The monoplane and cloudskimmer burn the arcane fuel item from the pack. `/vf ammo` gives the ammunition.

Sneak and right-click the passenger car, then sneak and right-click the locomotive, to couple them.
