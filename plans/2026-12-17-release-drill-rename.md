# Brief: release the `edify` to `drill` skill-name fix

2026-12-17. From a session in the drill repository. The Claude Code plugin
`edify` is now `drill`, and its skills are invoked `drill:<name>`.

This session edited one shipped reference file,
`skills/test-discipline/references/genuine-red.md`: `edify:dispatch` became
`drill:dispatch`. The change is in the working tree, uncommitted.

Please review and commit it, and cut a release so the shipped skill text names
the right skill.
