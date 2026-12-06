# Upgrade guide

Applies to: `src/**`, `UPGRADE-*.md`

- Identify the source and target releases. Update the target major release's guide with each relevant public API deprecation or breaking change. Extend an existing entry before adding another.
- Write from the target release's post-release perspective: removed APIs have been removed, not merely deprecated or awaiting removal. Omit transitional coexistence; show old APIs only as migration references or before examples.
- Tell callers what to replace, rename, remove, or migrate. Identify the confirmed replacement or state that none exists. Cover signature, return-type, and behavior changes.
- Focus on the new library API and required caller changes. Follow the existing topic headings and likelihood-of-impact formatting.
- Verify replacements against the target release's API and official Apple documentation. Separate confirmed release decisions from proposals; do not invent replacements or claim planned APIs are implemented.
