# Statistics

Trace saved values to the code that updates them. For each proposed metric give its stable path, unit, source, reset behavior and the decision it supports. For example, lifetime coins earned can measure acquisition while current coins measure balance. A pickup changes local state. Upload at a checkpoint.

## Build a complete snapshot

Allowlist non-personal scalar data. Use a nonempty JSON object under 128 KB with up to 256 finite numbers, booleans or short categories and at most eight levels. Use lowercase snake_case keys. Keep categories within 64 characters, starting with an alphanumeric character and using ASCII letters, digits or `._:+-`. Exclude arrays, identifiers, free text, credentials and save blobs.

Stamp each new snapshot before comparing it with the last accepted one. Use the running release string and let the bundled SDK supply sdk_version. Count both fields toward the limit. Keep queued payloads immutable across retries.

| SDK | Stamp | Request sync at sign-in |
| --- | --- | --- |
| [JavaScript](https://github.com/indie-player-one/sdk-js/blob/main/ipo-login.mjs) | `withGameVersion(snapshot, gameVersion)` | `login({ clientId, origin, challenge, stats: true })` |
| [Godot](https://github.com/indie-player-one/sdk-godot/blob/main/ipo_login.gd) | `with_game_version(snapshot, game_version)` | `login(client_id, origin, true)` |

## Deliver

After progress loads, POST the stamped object as JSON to `/api/v1/stats` with the player's Bearer access token. The token selects game, player and environment. A client-reported score alone cannot establish fair play.

Before expiry, serialize refresh requests to `POST /oidc/token` on the same issuer. Form-encode grant_type=refresh_token, client_id and refresh_token. Replace both tokens together and use expires_in in seconds. Discard stale responses on session changes. Require sign-in after revoked access or failed renewal.

Check for changes at saves, match ends or checkpoints and every five minutes during long sessions. Keep one in-flight request per player and only the newest pending state. Wait at least 60 seconds between attempts, honor Retry-After on 429 and back off on temporary failures. Isolate queues by game, environment and profile. Never block local saving.

## Guests

Only collect after consent. Generate a private random ID with `createAnonymousId()` or `create_anonymous_id()` per installation, local profile and client ID. POST JSON containing clientId, anonymousId and the stamped object under stats to `/api/v1/stats/anonymous` without cookies or authorization.

Explain that merging transfers guest history to the signed-in account. With consent, pause and drain guest uploads. For a single unbound profile pass anonymousId to JS stats login or anonymous_id as the fourth Godot login argument. The SDK merges before success.

For bound profiles omit the ID at login. Verify the selected profile, account, environment and consent first. Then use Godot's `await sdk.merge_guest(anonymous_id, access_token, origin)` or POST JSON containing anonymousId to `/api/v1/stats/merge` with Bearer authorization in JS. Use only one merge path. Retry only for the same account. Verify success and recheck the active binding before clearing the guest ID and pending guest uploads. Send the current signed-in state.

On consent withdrawal stop guest collection and clear the ID. Never reuse consumed IDs or fall back to guest tracking on token expiry. Test profile switching during upload and merge, offline recovery, duplicate checkpoints and a release-only change.
