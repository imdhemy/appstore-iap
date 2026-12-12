# AI guidance maintenance

`ai/` is the canonical, reviewed source for this repository's AI guidance.
Generated runtime directories are disposable outputs and remain untracked. Root instruction files are generated and
committed.

## Publishing

Publish all supported agent layouts with:

```sh
make publish
```

The publisher reads `publish.yaml`, replaces mapped runtime directories, and writes the generated root instruction
files. It accepts only the documented manifest shape.

## Ownership

- `ai/instructions.md`, `ai/guidelines/`, `ai/rules/`, and `ai/skills/` are canonical.
- `.agents/` and `.claude/` are generated runtime directories and are ignored by Git.
- `AGENTS.md` and `CLAUDE.md` are generated from `ai/instructions.md` and committed.

When changing guidance, update the canonical source, publish it, and commit the regenerated root instruction files.
