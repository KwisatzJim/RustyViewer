# Contributor guidance

Keep image processing, batch operations and file writes in Rust. Preserve the
confirmation for unexported edits and Batch studio’s no-overwrite behavior. Add
focused regressions for changes to history, image data, validation or file safety.

Use disposable generated images for validation. Run `cargo fmt --check`,
`cargo test --locked`, `npm run check` and `npm run version:check`. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the full checks. The Rust suite can
run without a player or a desktop window. The IPC test uses a mock Tauri runtime. Use
[RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for native playback and packaging
validation on the target platform.
