# Orbit Cloud: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
```

Provider adapters are installed as sibling local packages during development. Their unit tests use injected fake asynchronous SDK clients and must not require ambient cloud credentials. Live checks remain separate, explicit jobs and must use a dedicated non-production account, project, or subscription.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 15 contract
tests, Ruff lint and format checks, strict mypy, and wheel/sdist builds pass on each interpreter.
These checks cover only the provider-neutral contract; they do not verify any cloud API or hosted CI.

## Release readiness

The package manifest currently declares `0.2.0a1`. CI validates the Python 3.11–3.14 matrix,
audits dependencies, builds both distributions, and installs each archive into a separate temporary
target without resolving dependencies before verifying imports. There is no package-publishing job;
these checks do not establish adapter compatibility on a package index or release provenance.

Before a release:

- Update the package version and changelog. Review Python support, Pydantic and development-tool
  bounds, license metadata, and the packaged README.
- Require hosted CI, dependency auditing, and both distribution builds on the exact release commit.
- Install and exercise the wheel and source distribution in a clean environment against the
  declared dependencies. Inspect archive contents and metadata, including `Requires-Python` and
  dependency constraints.
- Check each supported AWS, Azure, and GCP adapter's declared Orbit Cloud range against the candidate
  version and verify that compatible distributions exist on the configured package index. Test the
  provider-neutral contract using deterministic clients; document provider-backed evidence
  separately in a dedicated non-production environment.
- Review query/result bounds, pagination-token handling, error redaction, credentials, SDK timeout
  and cancellation behavior, and adapter cleanup responsibilities against the operations and
  security guides.
- Add and review a protected publishing workflow with artifact provenance and short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Do not infer cloud-provider support or production deployment readiness from this contract package's
local tests or hosted build alone.

## Contribution expectations

Add focused regression coverage for input bounds, query translation, cursor replay, cancellation, sanitized failures, timeouts, concurrency, partial results, and client lifecycle. Update the README, ADR, and relevant guide when the public contract, configuration, security property, provider support, or operational behavior changes. Report exact Python and SDK versions and services exercised; local checks do not imply hosted CI, live provider support, or release validation.
