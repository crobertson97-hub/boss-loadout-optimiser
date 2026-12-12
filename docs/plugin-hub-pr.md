Boss Loadout Optimiser is a preparation tool. Pick a boss, and it works out the best gear and 28-slot inventory **from the items in your own bank**. It shows the DPS maths behind the choice, highlights what to withdraw, and can show the setup as a Bank Tags view or copy it as an importable tag tab. It also suggests upgrades ranked by gp per DPS gained, and keeps a library of static ground-marker tile packs.

Repository: https://github.com/crobertson97-hub/boss-loadout-optimiser

**What it does not do**
- No input of any kind: it never clicks, withdraws, equips or moves anything. It adds no menu entries and does not change any interface.
- Nothing runs during a fight. There is no attack, projectile or phase tracking, no timers, no hazard warnings and no prayer advice. Offensive prayer is only an input to the DPS maths.
- Tile packs are fixed lists that the player chooses. Nothing is worked out from the boss's state.
- **No network requests.** Item prices and icons come from the client's own `ItemManager`. Bank contents, profiles and tile packs stay on the machine.
- No reflection, no file I/O and no extra dependencies. It uses `build=standard`.

**DPS accuracy:** the DPS engine is checked against the OSRS Wiki DPS calculator on 364 loadouts covering every supported boss, phase and style, and all of them match exactly. Bosses whose phase weights are assumptions are marked "partly validated" in the panel.

**On the "new high-end PvM boss plugins" rule:** this is a gear and inventory planner, the same kind of plugin as Inventory Setups, Best DPS and Tile Packs. It has no features that act during a fight. It is organised by boss only because that is how players plan their gear. If you see it differently, I'm happy to change or remove anything you flag.

**Things I'd like your view on**
1. **Ground Markers install.** "Add to Ground Markers" writes to the built-in `groundMarker` config group using `ConfigManager.setConfiguration`. It only appends, asks for confirmation first, and can be undone. If hub plugins shouldn't write to another plugin's config, I'll remove it; "Copy JSON" already covers the same use.
2. **Bundled wiki data.** `items.json` and `monsters.json` come from the OSRS Wiki via osrs-dps-calc, under CC BY-NC-SA. Attribution is in `NOTICE.md`. Is that enough?
3. **Bank snapshot in config.** It uses about 10 bytes per bank item per account, similar to Bank Memory.
4. **Jar size.** The bundled data is about 1.2 MB uncompressed.

**Testing**
- Automated: 128 tests, including the 364 wiki-calculator comparisons.
- Live client (developer mode, my own account and bank):
  - Login, bank reading and quest requirements.
  - Optimised setups checked against the wiki DPS calculator.
  - Bank highlighting, "Show setup in bank" and the imported tag tab.
  - Tile pack install into Ground Markers, and undo.
  - Profiles kept across a client restart and kept apart per account.
  - Upgrade prices.
  - No stutter while optimising, and no plugin errors in `client.log`.

  The full checklist is in `docs/verification-report.md`.
