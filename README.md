# One Dark Extended Zed theme

Updated fork of [uonick/zed-one-dark-extended](https://github.com/uonick/zed-one-dark-extended) brought up to date with Zed's `v0.2.0` theme schema and newer tokens, using palette values from VS Code's One Dark Pro.

### What's updated
- Upgraded to `https://zed.dev/schema/themes/v0.2.0.json`
- Fixed unreadable inline diagnostics by defining dark translucent `warning.background`, `error.background`, `info.background`, and `hint.background` (plus matching borders)
- Added newer Zed UI tokens (`version_control.*`, `search.active_match_background`, `editor.hover_line_number`, `editor.indent_guide*`, `panel.indent_guide*`, `editor.document_highlight.bracket_background`, `title_bar.inactive_background`, `pane_group.border`, `accents`)
- Filled in missing text, icon, surface, scrollbar, terminal, and syntax tokens (46/46 syntax tokens, no italics)

### Install locally
Copy or symlink `themes/One-Dark-Extended.json` into `~/.config/zed/themes/`, or load this repo via **Extensions → Install Dev Extension** in Zed.

### Screenshot

![screenshot](screenshots/theme.png)
