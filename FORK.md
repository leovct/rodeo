# Fork

What this fork changes against its upstream, and why: our commits not in upstream (`git log --oneline --no-merges upstream/main..main`), grouped by change. Any change to the fork updates this file in the same session.

- Upstream: https://github.com/lukeed/rodeo (`main`).
- Fork: https://github.com/leovct/rodeo (`main`), cloned at `~/Documents/external/ai/rodeo`.

tldr: rodeo is the terminal UI for herdr-core (`hc`) that I use to watch and drive agents. The fork scopes the agents panel to the current workspace and makes the sidebar able to show the factory's hc labels (`factory.member`) cleanly. All changes are opt-in config keys; defaults match upstream.

- `ui.agent_panel_scope = "current"` lists only the selected workspace's agents, and `previous_agent`, `next_agent` and `focus_agent` follow it. Why: keep the panel to the workspace in view, as when two factories run side by side (d0a0aaa).
- Dotted custom sidebar tokens and rule prefixes: a token such as `$factory.member` can be shown, with a `prefix` before its value. Why: factory names each member through a dotted hc label, which the sidebar could not read, and a prefix shows a role emoji before the member name or, with `hide = true`, a short model name in place of the model id (270822f).
- Token `sep`: a token can replace the separator drawn before it, and the first visible token draws none. Why: wrap a label in brackets only when the label before it shows (fff44c8).
- `row_divider = true` on the agents or spaces sidebar draws a short line, nine tenths of the row wide, between rows. Why: separate rows that span several lines of tokens (875a062, 36124f3).
