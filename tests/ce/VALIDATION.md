# In-game validation — 2026-10-26

Tested the final compatibility XML in macOS RimWorld 1.6.4871 rev597 with Combat Extended 16.7.4.0 (`979aed6f0d-rel`). Each run used a fresh disposable profile and the real game executable. All runs completed with zero failed assertions and no detected exceptions, XML/def resolution errors or patch operation failures.

- PASS: Animal Apparel: Framework + VEF; upstream patch enabled (1077 assertions).
- PASS: Animal Gear + VEF; upstream patch enabled (1077 assertions).
- PASS: Animal Apparel: Framework + VEF; upstream patch disabled (1077 assertions).
- PASS: CE alone with Demigryphs; no VEF or animal apparel framework (828 assertions).

The checks include standalone and upstream-first XML replay, idempotence, unique stats and natural armor groups, all nine spawned breeds using CE melee damage, all available apparel equipped with valid materials, exact sharp/blunt armor values, shield coverage/deflection and render frames.

At normal quality, steel helmets resolved to sharp armor 3–3.75 and blunt armor 4.5–5.625. Steel shields resolved to 7–8 sharp and 10.5–12 blunt. Steel animal plate resolved to 4.5–5 sharp and 6.75–7.5 blunt. Demigryph-leather barding resolved to 0.4 sharp / 0.32 blunt, and banners to 0.05 sharp / 0.04 blunt. These are CE armor units, not vanilla percentage values.

The development packager passed XML and both supported-version load-map validation. Its ZIP contains all six CE patch files and excludes the test harness.

RimWorld 1.7 was not tested in-game: installed/current CE declares support only for 1.6. Both versions select the same compatibility folder. These smoke checks do not establish long-term gameplay balance, projectile flight behavior or player menu/recipe interactions.

## Natural armor update — 2026-11-07

Merged the current `dev` branch before adding breed-specific natural hide armor. The exact ratings are documented in the compatibility README; heat armor is zero for all nine breeds.

Static XML replay passed 114 assertions across missing, existing and mixed armor-stat inputs: exact values for every breed, unique stats, unchanged movement/health values, and identical output after a second application. This replay used Python ElementTree to interpret the conditional/add/replace operations, not Verse. Shared 1.6/1.7 XML/load-map validation and development packaging passed.

The game runs recorded above predate these natural armor ratings. No new in-game run or gameplay balance test was performed for this update.

## Collision body shapes — 2026-11-09

Added the missing CE `RacePropertiesExtensionCE.bodyShape = Quadruped` for all nine breeds in the shared content. The patch preserves other extension fields and handles absent or existing extensions and body shapes.

The regression harness now checks unique race extensions and resolved quadruped shapes, then exercises CE collision factors for resting and downed adults and collision bounds for downed adults. The game-log check explicitly rejects `CE returning BodyType Undefined`.

PASS: Real macOS RimWorld 1.6.4871 with CE, without VEF or animal apparel frameworks, with CE's bundled Demigryph patch enabled (1006 assertions) and disabled (1006 assertions). Both runs completed with no detected game-log errors, including no BodyType Undefined error. Verse XML replay also passed repeated application with and without the bundled patch. Shared 1.6/1.7 load-map validation and development packaging passed. RimWorld 1.7 was not run.

## Demigryph leather stuff power — 2026-12-13

Raised CE sharp/blunt stuff power for all three Demigryph leathers from 0.05/0.04 to 0.4/0.08, in both the replace and add branches. The harness now checks each leather's resolved stuff power and normal-quality CE parka and duster armor made from Demigryph leather. Its expected values for leather-derived apparel were updated: Demigryph-leather barding (multiplier 8) is now 3.2 sharp / 0.64 blunt (was 0.4 / 0.32), and Demigryph-leather banners (multiplier 1) are now 0.4 / 0.08 (were 0.05 / 0.04). Steel helmets, shields and plate barding are unchanged.

Ran on macOS RimWorld 1.6.4871 (standalone test install at `~/Games/RimWorld-ModTesting/Game-1.6`, passed with `--game`; the Steam install is now 1.7) with Combat Extended 16.7.4.0 and CE's bundled Demigryph patch enabled:

- PASS: `python3 tests/ce/run_game.py --game <Game-1.6> --framework apparel` — Animal Apparel: Framework + VEF (1260 assertions, 0 failures).
- PASS: `python3 tests/ce/run_game.py --game <Game-1.6> --framework gear` — Animal Gear + VEF (1260 assertions, 0 failures).

Resolved values: each leather 0.4 / 0.08; CE parka 1.6 mm RHA / 0.32 MPa and duster 2.0 mm / 0.4 MPa at normal quality. Both runs reported no detected game-log errors. XML well-formedness and the development packager passed. The bundled-patch-disabled and no-VEF variants, RimWorld 1.7 and gameplay balance were not run.
