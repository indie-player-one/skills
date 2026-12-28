# Story milestones

Read the level registry, save migration code and completion transitions. Decide whether the game reports entry or completion and keep that meaning consistent. Send the stable current `milestone_id` in the complete snapshot. Prefer persistent content IDs over translated names or array positions. Check whether rapid transitions can skip a checkpoint between uploads.

For a proposal, show the ordered groups, milestone names, incoming IDs and any unresolved aliases. Use `get_milestones` in the requested environment to reconcile with the existing tree. Dev and Prod have separate counts but share the tree and ignored IDs. A Dev-only edit to that configuration is unavailable.

For an authorized change:

1. Check `get_game`. Enabling story mode uses `update_game` with storyType set to `linear` or `open_world`. Choose based on actual progression. Preserve existing settings.
2. Read a fresh `get_milestones` result. Preserve stable node IDs, order, existing aliases, ignored IDs and unrelated branches. Every node has a unique id and name. A group has type `group` and children. A leaf has type `milestone` and a nonempty milestone_ids array. Each incoming ID can occur in one leaf or the ignored list.
3. Call `set_milestones` with gameId, returned revision, complete ordered tree and complete ignored list. On conflict reload and reconcile the requested difference. Stop if the same mapping changed incompatibly.
4. Read back the tree and check `get_progression` for the intended environment and optional exact version. Remapping can change how old samples appear.
