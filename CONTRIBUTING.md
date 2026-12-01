# Contributing to ConductScience Foundation

Thank you for your interest in contributing to open scientific infrastructure at https://github.com/ConductScience-Foundation.

## Ways to Contribute

- **Bug reports & reproducible test cases:** Open an issue in the relevant repository with exact steps, versions, and expected vs. actual behavior.
- **Code & documentation pull requests:** Fix bugs, add repository adapters, improve docs, or strengthen test coverage.
- **Repository capability pledges:** Data repository teams can submit or update capability mappings directly in https://github.com/ConductScience-Foundation/share-pledges.

## Pull Request Workflow

1. Fork the target repository and create a topic branch from `main` (for example, `fix/adapter-parsing` or `feat/zenodo-pledge`).
2. Install development dependencies and confirm the existing test suite passes locally:

   ```bash
   python -m pytest -q
   ```

3. Keep changes focused and add deterministic unit tests for every bug fix or new capability.
4. Preserve contract integrity:
   - Never silently modify pinned JSON contract schemas or SHA-256 manifests without updating the versioned specification and verification tests.
   - Never commit secrets, API keys, local machine paths, or private/customer data.
5. Follow plain, concrete technical prose in documentation and UI copy. Include full `https://` URLs without truncation.
6. Open a pull request against `main` and fill out the PR checklist.

## Licensing & Attribution

By submitting a pull request, you agree that your contributions will be licensed under the target repository's existing open-source license (`MIT` or `Apache-2.0`).

All repositories in this organization follow the [Code of Conduct](https://github.com/ConductScience-Foundation/.github/blob/main/CODE_OF_CONDUCT.md).
