# API migration and compatibility

Applies to: `src/**`, `tests/**`, `UPGRADE-*.md`

- Identify the target release and the affected public surface before changing an API.
- In the current major release, retain existing public APIs. Add verified newer Apple API capabilities as separate domains and use compatibility bridges only when an existing public surface must delegate.
- Mark library deprecations only when a supported replacement is implemented and verified against Apple documentation. State the replacement and removal target in the PHPDoc.
- Keep behavior, signatures, return types, and documented error behavior compatible in the current major release unless the task explicitly authorizes a break.
- For the next major release, remove only deprecated surfaces with confirmed replacements. Do not claim a removal, mapping, or migration path before it exists.
- Add focused coverage for both the retained compatibility behavior and the new API behavior whenever a bridge is introduced.
