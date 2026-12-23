# Orbit Email: development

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

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the provider-neutral message/address/sender APIs,
license, typing marker, and dependency metadata. Verify clean installation on CPython 3.11–3.14
without an SMTP or cloud provider SDK dependency.

Review message validation against the README. Confirm mailbox syntax uses the documented standard
library parser without implying mailbox existence; retain bounds for subject controls, body size,
recipient count, per-attachment size/count, and total message size. Preserve attachment filename
header/path checks, BCC envelope behavior, and redacted representations for addresses, content,
attachments, and receipts. HTML remains caller supplied and unsanitized; release docs must require
application content policy for untrusted HTML and validation of caller-supplied media types.

Keep sender ownership and result semantics explicit. Provider adapters own SDKs, credentials,
connections, retries, and shutdown; failures map to safe temporary/permanent errors without
recipients or content, and cancellation propagates. A temporary error can follow successful
provider acceptance, so neither the capability nor callers can infer a safe retry from that error
alone. Do not claim idempotency, exactly-once processing, queueing, or recipient delivery from this
contract.

Record deterministic contract tests and hosted CI separately from provider validation. A live
provider check should identify provider/API version, sandbox or account, sender/recipient setup,
attachment and BCC cases, accepted/rejected responses, ambiguous timeout behavior, and whether
delivery was observed by a recipient. Provider acceptance and recipient delivery are distinct
evidence; state unverified behavior clearly in release notes.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
