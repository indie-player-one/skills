# Troubleshooting

Find the first failing step. Reproduce in Dev where possible. Record status codes, timestamps, environment and SDK version. Redact tokens, challenge URLs, guest IDs and player data.

| Symptom | Check |
| --- | --- |
| invalid_client | Compare the exact string ID, origin, environment and publication status. A draft can use Dev. |
| Login hangs | Check that the challenge is visible, the SDK node or UI remains alive, and the target device can reach the issuer. On mobile, localhost points to the device. Check browser connect-src. |
| Sign-in works but stats fail | Verify stats access was requested. Inspect token expiry, refresh rotation and privacy consent. A changed notice can require renewed consent. |
| Validation error | Compare the actual serialized payload with [snapshot limits](statistics.md). Signed-in requests use the object directly. Guests wrap it under stats. |
| Guest HTTP 409 | Check for a consumed ID after merge. Stop stale queued requests. Never replay that history for another account. |
| HTTP 429 | Check concurrent senders and checkpoint bursts. Honor Retry-After and coalesce the latest state. |
| Accepted but invisible | Verify gameId and environment, last snapshot time, exact version, Berlin day boundary, field discovery and ignored paths. Check whether history was enabled when the sample was replaced. |
| Inconsistent progression | Check [milestone aliases](milestones.md), version filters, skipped checkpoints and the difference between latest position and lifetime reach. |
| Publisher tools fail | Check the Developer session, OAuth connection, publisher membership and role. Reconnect if the approving session ended. |

Retest the specific failing transition. Verify server acceptance and dashboard visibility separately. Avoid disconnecting a game as a troubleshooting shortcut because it deletes the connection and statistics history.
