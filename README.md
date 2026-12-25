# Cobblemon data in JSON and CSV

Every Pokémon, spawn rule, evolution, drop, TM, recipe, structure, habitat and ride of **Cobblemon 1.8.4** (Minecraft 1.21.1), read from the files of the mod. Names in English and French. No key, no account: load the files straight from a URL, for your Discord bot, your site or your spreadsheet.

| File | What is inside | Entries |
|---|---|---:|
| [json/pokemon.json](json/pokemon.json) | names, types, base stats, abilities, catch rate, egg groups, evolutions with their conditions, forms | 1,025 |
| [json/spawns.json](json/spawns.json) | every spawn rule: biomes, time, weather, height, light, nearby blocks, structures, levels, herds | 5,176 |
| [json/evolutions.json](json/evolutions.json) | every evolution: level, item, trade, friendship, time, move, biome, and one plain sentence that sums it up | 692 |
| [json/learnsets.json](json/learnsets.json) | moves each Pokémon learns: by level, TM, egg, tutor | 1,025 |
| [json/moves.json](json/moves.json) | type, category, power, accuracy, PP | 795 |
| [json/drops.json](json/drops.json) | what each Pokémon can leave when it is knocked out | 945 |
| [json/tms.json](json/tms.json) | recipe of every TM | 334 |
| [json/recipes.json](json/recipes.json) | crafting grids, Campfire Pot, furnace, brewing stand, smithing table | 523 |
| [json/structures.json](json/structures.json) | ruins, towers and boats added by the mod: biomes, depth, `/locate` command, contents | 36 |
| [json/habitats.json](json/habitats.json) | the habitats added in 1.8 and the Pokémon that live there | 51 |
| [json/rides.json](json/rides.json) | rideable Pokémon on land, in the air and in water: seats, stats, speed | 148 |
| [json/mods.json](json/mods.json) | the most downloaded add-ons, compared with the code of 1.8.4 | 271 |

The same tables for people: [an Excel workbook](cobblemon-1.8.4-spreadsheet.xlsx) with filters, [the same workbook in Google Sheets](https://docs.google.com/spreadsheets/d/1JxE57_Lq6D9bBu2fEJ08BXCE3ObPvO4CJOOyfcPY0Bc/edit?usp=sharing) (no account needed), and [CSV files](csv). Prefer notebooks? The files are also [on Kaggle](https://www.kaggle.com/datasets/pokenyle/cobblemon-data).

## Load it

```js
const BASE = 'https://cdn.jsdelivr.net/gh/NYL3E/cobblemon-data@1.8.4-2/json/';
const load = (name) => fetch(`${BASE}${name}.json`).then((r) => r.json());

const spawns = await load('spawns');
const riolu = spawns.filter((rule) => rule.pokemon.some((p) => p.id === 'riolu'));
console.log(riolu[0].rarity, riolu[0].biomes);   // rare [ 'minecraft:cherry_grove', 'minecraft:frozen_peaks', … ]
```

```python
import json, urllib.request

BASE = "https://cdn.jsdelivr.net/gh/NYL3E/cobblemon-data@1.8.4-2/json/"
load = lambda name: json.load(urllib.request.urlopen(f"{BASE}{name}.json"))

french = {p["id"]: p["name"]["fr"] for p in load("pokemon")}
print(french["bulbasaur"])   # Bulbizarre
```

`@1.8.4-2` never changes: a correction gets a new number. This one corrected the fishing rules on December 23, 2026, and added `evolutions.json` and `structures.json`; `@1.8.4` still serves the first files. `mods.json` is updated as add-ons are: load it with `@main`, which follows the newest files. [jsDelivr](https://www.jsdelivr.com/) serves the files for free and allows requests from any website.

## The fields of `spawns.json`

| Field | Meaning |
|---|---|
| `id` | file and name of the rule in `data/cobblemon/spawn_pool_world` |
| `rarity` | the game's own bucket: `common`, `uncommon`, `rare`, `ultra-rare`, or `boss` for a herd led by an Alpha |
| `biomes` | vanilla biomes where the rule works, with the tags unfolded and the excluded biomes removed |
| `biomeTags` | the raw tags, useful with a biome mod |
| `position` | `grounded`, `surface`, `submerged`, `seafloor` or `fishing` |
| `time`, `raining`, `thundering`, `moonPhase`, `canSeeSky`, `light`, `minY`, `maxY`, `nearbyBlocks`, `structures`, `slimeChunk`, `fishing` | conditions, as the game reads them; a missing field means no condition |
| `skyLight` | light that comes from the sky, from 0 to 15: 0 to 7 means underground, 8 to 15 outdoors, even at night. **On a `fishing` rule, it is the light right above the bobber**, torches and time of day included |
| `pokeSnack` | `required`: only around a placed Poké Snack. `never`: not around one. Missing: both |
| `needsMod` | the rule needs a biome, a structure or a block from another mod, so it does nothing with Cobblemon alone |
| `where` | the same conditions in words, in English and French |
| `pokemon` | who spawns: `id`, `form`, `alpha`, `level` (lowest and highest), `role` in the herd, `heldItem` |

`nearbyBlocks` means one of these blocks, at most 4 blocks away sideways and 2 up or down. When fishing, at most 5 blocks from the bobber, in any direction.

## The fields of `evolutions.json`

| Field | Meaning |
|---|---|
| `pokemon`, `into` | who evolves and into what, forms included (`Alolan Rattata`) |
| `method` | `level`, `item` (used on the Pokémon) or `trade` |
| `minLevel`, `friendship`, `time`, `itemUsed`, `itemHeld`, `move`, `gender`, `biomes` | conditions; a missing field means no condition |
| `heldItemConsumed` | `true`: the held item is gone after the evolution; missing: the Pokémon keeps it |
| `leaves` | the item that falls next to the Pokémon when it evolves |
| `moreInSentence` | `true` on 83 evolutions with a rarer condition (moon, rain, stats, nature, battles, party): it has no field of its own, read `sentence` |
| `sentence` | the whole condition in words, in English and French |

`minLevel` is a threshold. The game checks a `level` evolution every second for the Pokémon of your party, out of battle: with no `minLevel`, there is no level to gain.

## What the raw files do not tell you

A `.jar` is a zip, and its spawn rules are plain JSON, so you can read them yourself. Five things surprised us:

- **Presets add, they do not restrict.** A rule names presets such as `natural` or `urban`, each with its own conditions. When the rule and the preset both hold a list, the lists are joined and one match is enough: `natural` with `treetop` means on the ground *or* in a tree.
- **Some tags are empty.** A biome tag points to other tags, and some of those only exist with another mod. 632 of the 5,176 rules do nothing with Cobblemon alone. They look like the others; here they carry `needsMod`, and so do three rules that ask for a bait no rod accepts.
- **A release can change the results without changing a rule.** The spawn files of 1.8.3 and 1.8.4 say the same thing, but 1.8.3 lacked seventeen lists of structures, so 459 rules, for 162 Pokémon, could not work.
- **Fishing reads another light.** A fishing rule with `maxSkyLight: 7` looks like a cave rule. The game compares it with all the light above the bobber, so it also works outside at night, and a torch nearby stops it. The conditions of the presets are ignored too (`urban` asks for no concrete), but what they exclude still counts.
- **In a herd, the level is not the one of the rule.** It is drawn once for the herd, then kept within the range of each member. `level` gives the result for each Pokémon.

## Good to know

- Spawn weights and drop percentages are left out on purpose: rarity stops at the game's bucket. The Cobblemon team has them in [its own sheets](https://drive.google.com/drive/folders/10MaF_o9llEstfYKD-WRA8EXWUfHiVqAG), one folder per major version.
- We compared the team's spawn sheet for 1.8.4 with the files these tables come from, on December 23, 2026. The 2,059 herds and the 2,054 habitat lines are the same, and so are the single spawns of 865 Pokémon out of 874. Eight more only differ because the sheet puts variants on one line. One real difference: Salazzle has four Poké Snack rules in the sheet and none in the 1.8.4 files.
- Legendary, mythical, Ultra Beast and Paradox Pokémon have no spawn rule in Cobblemon alone.
- 120 Pokémon have a file but are not in the game yet: `"inGame": false`.
- A server or a modpack can change all of this with a datapack.
- Mods are compared with the code, not played: `works` means that everything the mod calls still exists.

## Tools built with this data

- [Cobblemon MCP server](https://github.com/NYL3E/cobblemon-mcp): your AI assistant (Claude, Codex, Gemini CLI, Cursor) answers from these tables instead of from memory. It runs on your computer.
- [One search over every guide and table](https://pokerayou.academy/en/): a Pokémon, a move, an item or a recipe
- [Where every Pokémon spawns](https://pokerayou.academy/en/cobblemon-spawn-locations/), with a search by name and biome
- [Crafting recipes with their grids](https://pokerayou.academy/en/cobblemon-crafting-recipes/), [TM recipes](https://pokerayou.academy/en/cobblemon-tm-recipes/) and [drops](https://pokerayou.academy/en/cobblemon-drops/)
- [Command generator](https://pokerayou.academy/en/cobblemon-command-generator/) for `/spawnpokemon` and `/givepokemon`
- [Datapack generator](https://pokerayou.academy/en/cobblemon-datapack-generator/): custom spawns, starters and drops without writing JSON, and a checker for your files.
- [Catch rate calculator](https://pokerayou.academy/en/cobblemon-catch-rate/): the formula of 1.8.4 with every Ball, status and species. [Poké Ball recipes](https://pokerayou.academy/en/cobblemon-poke-balls/), with the three that changed in 1.7.
- [Settings checker](https://pokerayou.academy/en/cobblemon-config/): what the 118 settings of `main.json` do, and whether the game will read your file.
- [Breeding calculator](https://pokerayou.academy/en/cobblemon-breeding/): who can breed with whom in Cobbreeding, and the IVs to expect.
- [Friendship calculator](https://pokerayou.academy/en/cobblemon-friendship/): how many berries, levels or minutes a Pokémon needs, with its starting friendship and its appetite.
- [Held items](https://pokerayou.academy/en/cobblemon-held-items/): what each of the 126 does, measured in the battle engine of 1.8.4, and where it comes from. The same table as a [CSV](https://pokerayou.academy/outils/donnees/cobblemon-1.8.4-held-items.csv), in English and French.
- [Experience calculator](https://pokerayou.academy/en/cobblemon-leveling/): wins, candies and best opponents from one level to another. The experience value and growth rate of the 905 Pokémon as a [CSV](https://pokerayou.academy/outils/donnees/cobblemon-1.8.4-experience.csv).
- [Mod checker](https://pokerayou.academy/en/cobblemon-mod-checker/): drop your mods folder, see which mods do not fit Cobblemon 1.8.4. Nothing is uploaded.
- [Add-ons by use](https://pokerayou.academy/en/cobblemon-addons/): 167 of them in 10 groups, with version, loader and what each one needs.

Did you build something with it? Open an issue, we will add it here.

## En français

Les mêmes données avec les colonnes en français : [cobblemon-francais](https://github.com/NYL3E/cobblemon-francais). Les pages pour les joueurs : [pokerayou.academy/donnees](https://pokerayou.academy/donnees/).

Pour les cours de SNT et de NSI, au lycée : [trois exercices corrigés sur ces tables](https://pokerayou.academy/donnees/tp-nsi-pokemon/), au tableur, en Python et en SQL.

## Licence

Facts read from the files of [Cobblemon](https://gitlab.com/cable-mc/cobblemon), published under MPL 2.0; this repository is shared under the same licence. A link back to this page helps other people find it.

Made by the team of [PokéNyle](https://pokerayou.academy/), a free French Cobblemon server. Independent project, not affiliated with Cobblemon, Mojang, Nintendo or The Pokémon Company. Found a mistake? Open an issue with the name of the Pokémon.
