# Screaming architecture

Applies to: `src/**`, `tests/**`

Make new App Store API domains and operations visible in directory names. Use domain-first namespaces with operation directories.

## Version scope

- Identify the target release before applying this rule.
- In `1.x`, apply it only to new domains. Preserve existing receipt, JWS, server-notification, and value-object structure, including when adding operations.
- From the next major release onward, apply it to all domains. Migrate nonmatching domains only within the requested major-version scope.

## Domain and operation structure

- Use a singular domain namespace with one directory per operation.
- Give each operation a stateless action and a fully named request class. Requests contain all caller-supplied path, query, and body values.
- Return an action-specific response wrapper when the response contains data. Successful empty responses return `void`.
- Put domain-specific models in the domain's `Model` namespace. Keep genuinely shared API types in `ValueObjects`.
- Align tests with their domain and operation.

## Action boundaries

- Each action owns HTTP mapping and conversion. Inject only the collaborators it needs.
- Keep operations independently implementable. Defer a unified domain service or facade until usage justifies one.
- Preserve transport and conversion failures unless the documented Apple contract or public API requires translation.
