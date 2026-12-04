# FoxyMachines

A [Slimefun](https://github.com/mybezo/Slimefun4-Gugu) addon that adds machines, tools, weapons, armor, a sacrificial altar, quests and custom bosses.

Originally made by **GallowsDove**. This fork is fully translated to English and turns off the heavier features by default.

## Requirements

| | |
| --- | --- |
| Server | Paper 1.20.4 or newer |
| Java | 17 or newer |
| Slimefun | The [mybezo Slimefun edition](https://github.com/mybezo/Slimefun4-Gugu) ([latest build](https://github.com/mybezo/Slimefun4-Gugu/releases/tag/exp)); the machine speed needs it |
| GuizhanLibPlugin | Required, the plugin disables itself without it. [Download](https://github.com/mybezo/GuizhanLibPlugin) |
| AuraSkills | Optional, placed blocks from the Fill Wand are registered with it |

## Installation

1. Install Slimefun and GuizhanLibPlugin.
2. Put `FoxyMachines.jar` in your `plugins` folder.
3. Start the server once to generate `plugins/FoxyMachines/config.yml`.
4. Edit the config to enable the features you want, then restart.

You can disable any single item in `plugins/Slimefun/Items.yml`.

## Configuration

These features are **disabled by default**:

| Option | Default | Enables |
| --- | --- | --- |
| `ghost-blocks` | `false` | Ghost Blocks and the Ghost Block Remover |
| `chunk-loaders` | `false` | Chunk Loader |
| `forcefield-dome` | `false` | Forcefield Dome and Remote Controller |

Other options:

| Option | Default | Description |
| --- | --- | --- |
| `auto-update` | `true` | Automatic updates for official builds |
| `custom-mobs` | `true` | Bosses and custom mobs. When disabled, some recipes change and some items are removed |
| `max-chunk-loaders` | `8` | Chunk Loaders per player, `0` for unlimited |
| `gps-complexity-per-loader` | `7500` | GPS network complexity needed per Chunk Loader |
| `max-fill-wand-blocks` | `4096` | Maximum blocks the Fill Wand fills at once |
| `max-sponge-wand-blocks` | `16384` | Maximum blocks the Sponge Wand clears at once |
| `fill-wand-white-list` / `fill-wand-black-list` | | Materials or tags the Fill Wand allows or blocks |
| `quest-mobs` | | Mobs the swords can ask for in quests |
| `unbreakable-rune-blacklist` | | Addon items the Unbreakable Rune can't be used on |

> Upgrading from an older version? Your existing `config.yml` keeps `ghost-blocks: true`. The new `chunk-loaders` and `forcefield-dome` options start as `false`.

### Compressed machines

A compressed machine combines several machines into one. They are configured in `plugins/FoxyMachines/compressed.yml`:

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | All compressed machines |
| `multipliers.x8` … `multipliers.x64` | `true` | Each multiplier. Disabling one also disables the ones above it |
| `machines.ELECTRIC_GOLD_REFINERY` | `true` | Compressed Electric Gold Refinery |

| Multiplier | ID | Recipe (Compressor) |
| --- | --- | --- |
| x8 | `ELECTRIC_GOLD_REFINERY_X8` | 8 Electric Gold Refinery |
| x16 | `ELECTRIC_GOLD_REFINERY_X16` | 2 of the x8 |
| x32 | `ELECTRIC_GOLD_REFINERY_X32` | 2 of the x16 |
| x64 | `ELECTRIC_GOLD_REFINERY_X64` | 2 of the x32 |

- Each operation refines up to *multiplier* ingots at the normal speed, limited by the gold dust in both input slots and by the free output space.
- Energy use and energy capacity are multiplied, but an operation only uses energy for the ingots it refines.
- Only the highest enabled multiplier is listed in the guide under **Foxy Machines > Compressed Items** (the button at the bottom of the menu) **> Machines**. The lower ones are still craftable.
- Changes require a server restart. Missing options are added to the file automatically.

## Machine speed

The speed of the machines is set by the [mybezo Slimefun edition](https://github.com/mybezo/Slimefun4-Gugu), not by FoxyMachines: edit `plugins/Slimefun/machine-speed.yml` or use
`/sf tick speed <machine id> <multiplier>` (`1` = default, `2` = twice as fast). It applies to the Improvement Forge, the
Potion Mixer and the Electric Gold Refinery, and the compressed refineries use the speed of the original one. The energy per
tick follows the speed, so the energy per operation stays the same, and no item is changed. On a Slimefun without this feature
the machines run at their normal speed.

## Commands

The main command is `/foxymachines`, with aliases `/fm` and `/foxy`.

| Command | Permission | Description |
| --- | --- | --- |
| `/foxy quest` | `foxymachines.info` | Show the quest of the sword you are holding |
| `/foxy altar` | `foxymachines.info` | Link to a Sacrificial Altar build tutorial |
| `/foxy summon <MOB_ID>` | `foxymachines.admin` | Summon a custom mob |
| `/foxy listall` | `foxymachines.admin` | List all mobs spawned by FoxyMachines |
| `/foxy killall` | `foxymachines.admin` | Kill all FoxyMachines mobs in your world |

| Permission | Default | Description |
| --- | --- | --- |
| `foxymachines.info` | everyone | Basic commands |
| `foxymachines.admin` | op | Admin commands |
| `foxymachines.bypass-chunk-loader-limit` | op | Ignore the Chunk Loader limit |

## Content

### Machines
- Improvement Forge: upgrades the tier of Slimefun tools, weapons and armor
- Potion Mixer
- Electric Gold Refinery: click the recipe button at the top to switch the gold carat (left click = next, right click = previous), 14 input slots and 7 output slots. Has compressed versions (x8 to x64)
- Chunk Loader *(disabled by default)*
- Boosted Rails: 2.5x minecart speed
- Forcefield Dome: barrier with a 32 block radius *(disabled by default)*

### Tools
- Electric Elemental Staff: Wind, Fire and Fire II
- Berry Bush Trimmer
- Poseidon's Fishing Rod
- Remote Controller *(disabled by default)*
- Ghost Block Remover *(disabled by default)*
- Position Selector, Fill Wand and Sponge Wand

### Weapons
- Healing Bow
- Cursed Sword and Celestial Sword, both give quests
- Elucidator
- Acri Arcum

### Armor
- Aquatic Helmet
- Resistant Chestplate
- Fiery Leggings
- Light Boots

### Bosses and mobs
- Pixie Queen *(boss)*
- Headless Horseman *(boss)*
- Pixie
- Helldog

### Other
- Sacrificial Altar: sacrifice mobs for special drops
- Ghost Blocks: blocks you can walk through *(disabled by default)*
- Unbreakable Rune

**Tip:** [MobCapturer](https://github.com/ybw0014/MobCapturer) makes it easy to bring mobs to the Sacrificial Altar.

## Building from source

Requires JDK 17+ and Maven.

```bash
git clone https://github.com/mybezo/FoxyMachines.git
cd FoxyMachines
mvn package
```

The jar is written to `target/FoxyMachines.jar`. Every CI run also uploads the jar as a build artifact.

## Credits

- [GallowsDove](https://github.com/GallowsDove/FoxyMachines): original author
- [SlimefunGuguProject](https://github.com/SlimefunGuguProject/FoxyMachines): maintained fork this is based on

See [LICENSE](LICENSE).
