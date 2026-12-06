# Apple API fidelity

This library adapts Apple App Store APIs. Implement their documented contracts faithfully.

- Read the relevant official Apple documentation before implementing or changing an API mapping. Add precise `@see` links to the corresponding source classes or methods.
- Preserve Apple's terminology, field names, types, enum values, required and optional status, defaults, and input/output restrictions. Follow project conventions for PHP class names and architecture.
- Match documented HTTP methods, paths, parameter locations, headers, request bodies, response handling, and signing requirements.
- Preserve identifiers, timestamps, signed payloads, and large numbers without lossy conversions. Follow Apple's documented encodings.
- Derive test expectations from the documented contract, not assumptions in the implementation.
- If documentation conflicts, omits behavior, or leaves the requested outcome unclear, stop and ask for clarification. Do not invent a mapping or replacement API.

## API evolution

Before changing a deprecated or superseded Apple API integration, verify its current status and supported alternatives in official Apple documentation. Do not treat newer APIs as one-for-one replacements without confirming their documented contracts.

For every migration, identify public API breaks and target the appropriate release. Preserve compatibility in the current major release; remove deprecated library surfaces only in a subsequent major release and only after their supported replacements are confirmed in Apple documentation.
