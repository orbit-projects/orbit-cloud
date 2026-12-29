# Changelog

Notable user-facing changes are recorded here.

## Unreleased

### Documentation

- Remove workspace installation instructions and current publication-status text.

- Remove stale local test, lint, type-check, and build results from the development guide.
- Preserve valid punctuation in provider-native resource IDs, including IAM ARN names.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Document local workspace installation because the capability and provider are not available on
  public PyPI.
- Define a provider-neutral asynchronous contract for read-only cloud resource inventory, with
  bounded queries, provider-native scope and filters, and opaque pagination tokens.
- Return bounded normalized resource metadata and sanitized operation errors. Provider SDKs,
  credentials, query translation, network behavior, and client lifecycle remain adapter concerns.
- Document the supported Python 3.11–3.14 range and adapter upgrade guidance.
- Include the IBM Cloud Global Search adapter and its billing-account scope in the provider map.
