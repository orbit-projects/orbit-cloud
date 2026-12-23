# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Define a provider-neutral asynchronous contract for read-only cloud resource inventory, with
  bounded queries, provider-native scope and filters, and opaque pagination tokens.
- Return bounded normalized resource metadata and sanitized operation errors. Provider SDKs,
  credentials, query translation, network behavior, and client lifecycle remain adapter concerns.
