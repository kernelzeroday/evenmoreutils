# evenmoreutils roadmap

## Collection updates

- [x] Add the ready Rust tools `sparkle`, `seance`, `sd-tui`, and `grim_reaper`.
- [x] Add the initial `anime` rankings/search client.
- [x] Give `nyaa` standard help/version output, result limits, and a minimum-seeder filter.
- [x] Add the `weather-cli` and `stocks-cli` Rust CLI equivalents of the wxgtk and gtk-stocks GTK apps (sharing the apps' configs) as submodules.
- [x] Remove wiki's pager mode and honor its documented page width option.
- [ ] Create and publish the `kernelzeroday/anime-cli` upstream repository, then verify a fresh recursive clone can fetch it.

## Information browser TUI

Build a standalone Rust `info-tui` with a left-side source/story picker and a
right-side article or story preview. Start with Hacker News, Ground News, and
Metacritic; add Wiki and NetNewsWire after they provide stable machine-readable
outputs. Reuse the interaction patterns from `seance` (searchable list, preview,
help footer, resize handling) and the visual language from `sparkle` and `sd-tui`.

Keep each existing CLI usable for scripts. Add explicit TUI entry points (or start
the TUI only when attached to a terminal) while preserving JSON and pipe-friendly
output. Use child-process adapters initially where a CLI already has JSON output;
add small JSON commands to tools that need them instead of coupling unrelated
submodules as Rust libraries.

## TUI migration candidates

Assess tools by whether browsing a result set benefits from selection, preview,
and keyboard navigation. Prioritize `hn`, `metacritic`, `wiki`, `reddit`,
`youtube`, `anime`, and torrent search. Keep direct-control and one-shot utilities
as conventional CLIs unless an interactive workflow clearly improves them. Every
TUI addition should retain useful non-interactive commands and stdout behavior.

## Standardization

- Prefer Clap for help, version, validation, and shell-friendly option parsing.
- Preserve `--json` and make magnet/link output easy to pipe where relevant.
- Use consistent loading, empty-state, and error messages; check HTTP status codes.
- Keep a concise key-help footer, resize-aware layouts, and a clear detail pane in
  full-screen applications.
- Do not add a shared framework until at least two tools have a stable need for
  the same reusable component.

## Not included yet

`tengu` stays out until it is ready. `roku-cli` is already included. Other repos
should be added when they are Rust tools that fit the terminal utility collection.
