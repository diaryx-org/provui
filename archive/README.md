# Archive

`crates/provui-tui`, the terminal frontend, archived on 2026-11-19. It drew a
document's body with `leaf-ratatui` and its frontmatter with
`flower-ratatui`. leaf moved into flower (`flower-doc`, `flower-doc-editor`)
and its ratatui widget was archived there, not carried over, and provui-core
now builds on flower's crates: `flower-data` for the metadata editor (what
was `flower-core`) and `flower-doc` for the body (what was `leaf-core`). The
TUI could not follow without a terminal body editor, so it is kept here,
readable, and out of the workspace.

Nothing here builds as it stands. To build it, check out the last commit
before this archive, which still names leaf.
