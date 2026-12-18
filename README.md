# LangCore Live2D Studio Skill

A standalone Codex skill for creating, rigging, packaging, visually testing, and deploying characters for the LangCore Live2D Studio repository.

## Install

Copy this folder to `$CODEX_HOME/skills/langcore-live2d-studio` or `~/.codex/skills/langcore-live2d-studio`. Restart Codex or refresh the skill list if the new skill is not detected. Invoke it with `$langcore-live2d-studio`.

## Scope

The skill follows the repository's zero-SDK WebGL2 workflow. It is not a Live2D Cubism editor or `.moc3` generation workflow. It includes the upstream phase references, plus a Playground fallback protocol that distinguishes per-image generation from the repository's multi-layer batch backend.

## Source and License

Workflow references are adapted from [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio). See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE). No character art or runtime engine is bundled.
