# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because `orbit-email` is not available on public PyPI.
- Define bounded immutable email addresses, messages, attachments, and receipts with redacted
  representations and an asynchronous sender contract.
- Provide typed temporary and permanent send errors while leaving provider transport, retries,
  content policy, and delivery guarantees to adapters and applications.
- Remove current package-source assumptions from installation guidance and keep development checks
  focused on the provider-neutral contract.
