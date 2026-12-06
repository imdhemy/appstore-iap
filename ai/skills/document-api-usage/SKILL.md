---
name: document-api-usage
description: Write or maintain library usage guidance for a public App Store API operation or purchase lifecycle.
---

# Document API usage

## Read the context

Read the implementation and relevant existing guide. Verify examples against current source and follow `ai/guidelines/apple-api-fidelity.md` for API accuracy and official references.

## Write the guide

- Update an existing guide first. Put new guides under `docs/`, grouped by domain and user task.
- Lead with the reader's task and link to the relevant official Apple documentation.
- Show prerequisites and dependency setup once, before use. Identify caller-supplied inputs.
- Use fenced `php` examples with required imports, current public signatures, and meaningful names.
- Describe implemented behavior for the target release; keep proposed architecture separate from usage guidance.

## Review

Check example imports, inputs, calls, results, links, and heading anchors. Clearly mark application-specific placeholders.
