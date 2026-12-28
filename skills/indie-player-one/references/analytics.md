# Publisher analytics

State the game, environment, time window and any exact release filter. Use aggregate results where possible.

| Question | Evidence and limits |
| --- | --- |
| How large is the audience? | `get_player_stats` includes guests. Report total profiles, anonymous subset, 30-day active profiles and the seven Berlin calendar days of new players separately. A null MAU means tracking is unavailable. |
| Did new connections send data? | `list_recent_players` sorts by connection date. Compare connectedAt with lastActivity. This sample cannot identify the most active players. |
| Where do players stop? | `get_progression` returns unique reach and latest positions. Use the same environment for each version, and check aliases, ignored IDs and unmapped values first. |
| What does a field mean? | Compare `list_game_fields` and `get_field_mapping` with the game code. A numeric sample alone cannot distinguish lifetime totals from spendable balances. |

For a linear route with 100 profiles reaching A and 65 reaching B, report a reach gap of 35 profiles. Only interpret 35% as attrition if the same cohort had to pass A before B and had enough time to progress. A zero denominator gives no rate. Branches, skipped samples, changing releases and incomplete play can explain gaps. Group reach deduplicates profiles across children. Never sum child counts to reconstruct it.

## Configure fields

Mappings apply across Dev and Prod. Show the proposed paths, units, calculation, visibility, history and ranking implications. Counters track increases above the previous maximum. Balances measure net change. Enable history for gains, trends and best values. Earlier unretained samples cannot be recovered by enabling history later.

For requested edits, patch only named paths with `map_game_fields`. Keep new fields private and unranked unless sharing was requested. Ignoring a mapped field removes its metric. Use `unmap_game_fields` to return a path to discovery. Read back the mapping and report any remaining unknown paths.
