# Sign-in

Get the origin and public IDs from the game's setup prompt or existing configuration. Use the game origin for IPO requests (normally `https://indieplayerone.com`), separate from the publisher MCP endpoint. Drafts support Dev sign-in. Anyone with the Dev ID can test.

Integrate one device authorization attempt into the existing account UI. Keep play and local saves available during authorization. Device login needs no redirect URL. Present the verification link and a cancel action. Let the SDK poll.

- [JavaScript](https://github.com/indie-player-one/sdk-js/blob/main/ipo-login.mjs) uses `login({ clientId, origin, challenge, signal })`. Render the URL from the challenge callback. Abort on close and reject stale callbacks.
- [Godot 4](https://github.com/indie-player-one/sdk-godot/blob/main/ipo_login.gd) uses a Node in the scene tree. Connect `challenge`, `authenticated` and `failed` before `login(client_id, origin)`. Call `cancel()` when leaving the flow. Capture session fields before awaiting further work.

Use plain login for identity only. Request stats access only for sync. Keep tokens in memory, clear them on logout and prevent late callbacks from restoring a session. Never ship publisher tokens or game server keys.

For server-backed accounts, send the access token over HTTPS to the game backend. From there call `GET /api/v1/identity` on the configured trusted IPO origin with Bearer authorization. Require HTTP 200 and matching clientId and environment. Use the verified (clientId, playerId) pair. Linking existing accounts requires both sessions and explicit consent. Names can change.

Cloud saves require a separate authorization code flow with PKCE, a registered redirect and a published Prod client. Request only the needed save scopes alongside openid.

Test approval, repeat login, denial, cancel followed by late success, offline retry and logout. Verify existing progress survives each case. Test wrong-game and wrong-environment rejection on the backend.
