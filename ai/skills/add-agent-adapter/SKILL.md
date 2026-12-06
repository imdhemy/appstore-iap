---
name: add-agent-adapter
description: Create or update an AI agent adapter using this project's shared instructions and native skills.
---

# Add an agent adapter

## Check requirements

Read `ai/instructions.md`, `ai/README.md`, `ai/publish.sh`, and an existing adapter.
Verify the target agent's entry-point path, native skill discovery path, and skill format against its official documentation.

Shared skills use `<skill-name>/SKILL.md` with `name` and `description` frontmatter. If that format is incompatible, report the mismatch before changing the publisher.

## Create the adapter

Create `ai/adapters/<agent>/` with a lowercase, hyphenated name.

- Link its entry point directly to `ai/instructions.md`.
- Link its native skills directory to `ai/skills/`.
- Use relative symlinks calculated from each link's parent directory.
- Add only required agent-specific configuration; keep shared content canonical.
- Add generated destinations to the root `.gitignore`.

The publisher follows links, embeds baseline guidelines in the entry point, and replaces each file or link the adapter defines at the same path under the project root. Include only paths the adapter owns.

## Verify manually

Publish with `composer ai:publish -- <agent>`.

Check that the entry point contains shared instructions and baseline guidelines, the target agent discovers its skills, generated paths are ignored by Git, and republishing replaces modified output and removes stale skills.
