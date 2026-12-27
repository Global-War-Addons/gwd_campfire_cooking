Русский: [README.md](README.md)

# gwd_campfire_cooking — "Campfires and roasting"

A GlobalWar addon: a portable campfire kit and roasting mutant meat by a burning campfire. Lua scripts, DLTX sections,
strings and options; no base files are replaced or patched. The addon does **not** depend on `gwd_base_building`: it has
its own campfire zone and binder (built on the pattern of `gwd_base_building_decor_ext`).

## How to play

- **The "portable campfire" kit** (`gwd_campfire_cooking_kit_campfire`): use it in the inventory and a campfire is lit in front of you.
  Sold by technicians. For a test: the console command `gwd_campfire_cooking_give_kit`.
- **Controls:** the "Use" key within 2.2 m of the campfire with nothing under the crosshair puts the fire out or lights
  it. Put it out and press again at once (within a second) - the campfire is packed back into the kit.
- **Burning.** A campfire burns `burn_minutes` game minutes after it is lit (0 - never goes out) and goes away for good a
  game day after it was set. At most `max_fires` campfires of the addon per level, not closer than 5 m to each other.
- **Roasting.** Raw mutant meat in the inventory gets the item menu line "Roast" when any burning campfire of the game
  (a portable one, a camp's, a `gwd_base_building` one) is within `cook_radius`. All the pieces of the chosen kind are
  roasted at once, `cook_time_s` real seconds each (a minute at most). Walk away from the fire and the roasting stops,
  the meat is not spent. The raw meat is removed only when the roasting is done.
- **Roasted meat** - new items `gwd_campfire_cooking_*_meat`: satiety about x1.4, radiation x0.15, no health loss. The list "raw =
  roasted" is `gamedata/configs/plugins/gwd_campfire_cooking/recipes.ltx`; only mutant meat (`mutant_part_*_meat`).

## Save mode "save at a campfire"

Portable campfires **do not give the right to save** in the "save at a campfire" mode (the check box at the start of a
game). The addon does not touch the flag `_G.ALLOW_SAVING` by which the base decides it in `level_input.action_quick_save`
and `ui_main_menu`. Nothing in the base sets that flag now (checked in the scripts, gamedata and the engine sources), so a
campfire set by the player will not allow saving. The campfire zone is marked (`binder.gwd_cc_portable`, the section
`gwd_campfire_cooking_campfire_zone`): if the base starts to allow saving "near any burning `Z_CFIRE`", it must skip these campfires.

## How it works

- **The zone.** A campfire is a zone of the class `Z_CFIRE` (section `gwd_campfire_cooking_campfire_zone`, a child of the base
  `[campfire]`) made by the addon with `alife():create`. It has no model: the fire and the light are the particles of
  the zone.
- **The binder** (`gwd_campfire_cooking_fire`) is a child of `bind_campfire.campfire_binder`. The base binder puts out
  every campfire at the load unless it is in `m_data.campfire_states`; so the zone is put into
  `db.campfire_table_by_smart_names` under the key `gwd_cc_no_smart` (`bind_campfire.save_state` writes the burning
  campfires of all the keys; no smart has such a name, so the NPC schemes and the smart "turn the campfires off" pass do
  not touch them) and keeps its own record in `addons.state`.
- **Save** - `addons.state`: `fires = {[zone id] = {t, lit, lit_t, lvl}}`, time only through `utils.CTime_to_table`, at
  most 40 records. When a level loads, the records without a zone and the campfires older than a day are removed.
- **Unload.** `on_unload` takes back the subscriptions, the menu line, the command, the time event and the roasting
  timer. The server zones of the campfires stay in the save: without the addon they are orphaned - the engine skips an
  unknown section (`on_save_objects_skipped`).

## Options (the tab "Campfires and roasting")

| Option | Default | Meaning |
|---|---|---|
| Enable | yes | the addon works |
| Campfire burning | 120 (0-480) | game minutes after the light; 0 - never goes out |
| Roasting time per piece | 8 (2-30) | real seconds per piece |
| Roasting radius | 3 (2-8) | metres from a burning campfire |
| Campfires per level | 2 (1-5) | portable campfires of the addon |

## Not done (later)

A cooking window with a list; a "in water / indoors" check when placing; an own icon and model of the kit, own icons of
the roasted meat (now: the icons of raw meat and of the toolkit of the base, **own ones are needed for a release**); NPCs
cooking at the player's campfire; a "campfire lit / put out" event.

## Files

- `addon.ltx`, `catalog/` - the manifest and the catalog card;
- `gamedata/scripts/gwd_campfire_cooking_main.script` - entry: kit, menu, roasting, key, options;
- `gamedata/scripts/gwd_campfire_cooking_fire.script` - campfire: placing, fire, record, zone binder;
- `gamedata/scripts/gwd_campfire_cooking_common.script` - constants, options, save data;
- `gamedata/configs/mod_system_gwd_campfire_cooking.ltx` - DLTX: zone, kit, roasted meat;
- `gamedata/configs/plugins/gwd_campfire_cooking/recipes.ltx` - recipes;
- `gamedata/configs/misc/trade/...` - the kit in the assortment of technicians;
- `gamedata/configs/text/{rus,eng}/st_gwd_campfire_cooking.xml` - strings.