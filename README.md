# Indie Player One skills

Use your coding agent to connect a game to [Indie Player One](https://indieplayerone.com), check what reaches the dashboard and understand where players stop progressing.

## Install in a game project

From the game repository root, run this once for Codex. The command copies the [skill](skills/indie-player-one/SKILL.md) into the project and stops if the destination already exists.

```sh
(
  set -eu
  dest=.agents/skills/indie-player-one
  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  git clone --depth 1 https://github.com/indie-player-one/skills.git "$tmp/skills"
  mkdir -p "$(dirname "$dest")"
  mkdir "$dest"
  cp -R "$tmp/skills/skills/indie-player-one/." "$dest/"
)
```

For Claude Code, change the destination to `.claude/skills/indie-player-one`. Start a new session in the project. The installed files are a local copy. Review upstream changes before replacing them.

## Try it

- “Use $indie-player-one to add Dev sign-in to my Godot game. Keep offline play working.”
- “Review my save system and propose five IPO metrics. Show where each value comes from.”
- “Compare milestone reach in Prod for versions 1.2.0 and 1.3.0. Explain what the data can tell us.”
- “Check whether my game is ready for publication. Leave it unpublished.”

## Connect a publisher account

Local code work only needs the relevant [JavaScript](https://github.com/indie-player-one/sdk-js/blob/main/ipo-login.mjs) or [Godot](https://github.com/indie-player-one/sdk-godot/blob/main/ipo_login.gd) integration and the game's public configuration. For live publisher tasks, add the Streamable HTTP endpoint `https://publisher.indieplayerone.com/mcp` to your MCP client and authorize it with your Developer account.

For Codex, the server entry in `config.toml` is

```toml
[mcp_servers.indie_player_one]
url = "https://publisher.indieplayerone.com/mcp"
```

Check the callback origin before granting access. The connection covers all games available to your account, including private drafts. Your team role determines which actions are available. Keep secrets out of the skill and game repository.
