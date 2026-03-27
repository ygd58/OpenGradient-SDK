# Contributing to OpenGradient SDK

Thank you for your interest in contributing! This document covers everything you need to get started — from setting up your local environment to opening your first pull request.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [Project Structure](#project-structure)
- [Making Changes](#making-changes)
- [Testing](#testing)
- [Type Checking](#type-checking)
- [Commit Convention](#commit-convention)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)

---

## Code of Conduct

Be respectful and constructive. We welcome contributors of all experience levels. Harassment or discrimination of any kind is not tolerated.

---

## Getting Started

### 1. Fork and clone

```bash
# Fork the repo on GitHub, then:
git clone https://github.com/YOUR_USERNAME/OpenGradient-SDK.git
cd OpenGradient-SDK

# Add the upstream remote so you can pull future changes
git remote add upstream https://github.com/OpenGradient/OpenGradient-SDK.git
```

### 2. Set up credentials

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

You'll need:
- **`OG_PRIVATE_KEY`** — An Ethereum-compatible wallet private key. Get test tokens from the [OpenGradient Faucet](https://faucet.opengradient.ai).
- **Firebase vars** — Only required if you're working on Model Hub (upload/management) features. See `.env.example` for the full list.

---

## Development Environment

Python **≥ 3.11** is required.

### Install dependencies

```bash
# Install the SDK in editable mode with dev extras
pip install -e ".[dev]"

# Install additional dev tools
pip install -r dev-requirements.txt
```

### Verify the setup

```bash
# Run the test suite
make test

# Run type checking
mypy src/

# Try a CLI command
opengradient --help
```

---

## Project Structure

```
OpenGradient-SDK/
├── src/opengradient/      # Main SDK source code
├── tests/                 # Unit tests
├── integrationtest/       # Integration tests (require live credentials)
├── stresstest/            # Stress / load tests
├── examples/              # Standalone usage examples
├── tutorials/             # Step-by-step markdown tutorials
├── docs/                  # Additional documentation
├── templates/             # Code generation templates
├── CLAUDE.md              # Context file for Claude Code users
├── Makefile               # Common dev commands
├── pyproject.toml         # Build config and dependencies
├── dev-requirements.txt   # Dev-only dependencies
└── mypy.ini               # Type checker config
```

Key source layout inside `src/opengradient/`:

| Module | Responsibility |
|--------|----------------|
| `llm.py` (or similar) | TEE LLM inference — `chat()`, `completion()` |
| `alpha/` | Alpha Testnet: ML inference, workflow deployment |
| `models.py` | `TEE_LLM` enum, `InferenceMode`, `x402SettlementMode` |
| `client.py` | Top-level `Client` class |
| `cli/` | Command-line interface |

---

## Making Changes

### Branch naming

Always work on a feature branch, never directly on `main`:

```bash
git checkout -b <type>/<short-description>
```

| Prefix | When to use |
|--------|-------------|
| `feat/` | New feature or enhancement |
| `fix/` | Bug fix |
| `docs/` | Documentation only |
| `test/` | Adding or fixing tests |
| `refactor/` | Code restructure with no behaviour change |
| `ci/` | CI/CD pipeline changes |

**Examples:**
```
feat/windows-native-install
fix/async-wrapper-event-loop
docs/contributing-guide
test/llm-unit-tests
```

### Keeping your branch up to date

```bash
git fetch upstream
git rebase upstream/main
```

---

## Testing

### Unit tests

```bash
# Run all tests
make test

# Or directly with pytest
pytest tests/ -v

# Run a specific test file
pytest tests/test_llm.py -v

# Run with coverage report
pytest tests/ --cov=src/opengradient --cov-report=term-missing
```

Unit tests live in `tests/` and should **not** require live network access. Use `unittest.mock` or `pytest-mock` to mock external calls.

```python
# Example: mocking an LLM call
from unittest.mock import AsyncMock, patch
import pytest
import opengradient as og

@pytest.mark.asyncio
async def test_chat_returns_content():
    mock_resp = AsyncMock()
    mock_resp.chat_output = {"content": "Hello!"}
    mock_resp.transaction_hash = "0xabc123"

    with patch.object(og.LLM, "chat", return_value=mock_resp):
        llm = og.LLM(private_key="0xtest")
        result = await llm.chat(
            model=og.TEE_LLM.GPT_4O,
            messages=[{"role": "user", "content": "Hi"}],
        )

    assert result.chat_output["content"] == "Hello!"
    assert result.transaction_hash.startswith("0x")
```

### Integration tests

Integration tests in `integrationtest/` hit the live OpenGradient testnet. They require a funded wallet and are not run in CI by default:

```bash
# Only run if you have valid credentials in .env
pytest integrationtest/ -v
```

### What to test

When adding a new feature, include unit tests that cover:
- The happy path
- Invalid / missing input (error handling)
- Edge cases specific to your change

When fixing a bug, add a regression test that reproduces the bug before your fix.

---

## Type Checking

The project uses [mypy](https://mypy.readthedocs.io/) with the config in `mypy.ini`.

```bash
mypy src/
```

All new code must pass mypy without errors. Use proper type annotations on function signatures:

```python
# Good
async def chat(
    self,
    model: TEE_LLM,
    messages: list[dict],
    max_tokens: int = 100,
) -> TextGenerationOutput:
    ...

# Avoid
async def chat(self, model, messages, max_tokens=100):
    ...
```

---

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short summary>

[optional body]

[optional footer]
```

**Types:**

| Type | Use for |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `test` | Adding or updating tests |
| `refactor` | Refactoring without behaviour change |
| `ci` | CI/CD pipeline changes |
| `chore` | Dependency updates, housekeeping |

**Examples:**

```
feat(llm): add sync wrapper for chat() and completion()

fix(cli): resolve config init crash on Windows when APPDATA is unset

docs: add CONTRIBUTING.md with dev setup and PR process

test(llm): add unit tests for x402 settlement mode header generation
```

Rules:
- Use the **imperative mood** in the summary ("add", not "added" or "adds")
- Keep the summary line under **72 characters**
- Reference related issues in the footer: `Closes #42`

---

## Pull Request Process

### Before opening a PR

- [ ] Your branch is rebased on the latest `upstream/main`
- [ ] `make test` passes locally
- [ ] `mypy src/` passes with no new errors
- [ ] New code includes tests
- [ ] New public functions have docstrings

### Opening the PR

1. Push your branch and open a PR against `main` on the upstream repo.
2. Use a clear title following the commit convention (e.g. `feat(llm): add sync wrapper`).
3. Fill in the PR description:
   - **What** does this change do?
   - **Why** is it needed?
   - **How** was it tested?
   - Link any related issues: `Closes #42`

### Review process

- A maintainer will review your PR, usually within a few days.
- Address review comments by pushing new commits to the same branch — do not force-push after review has started.
- Once approved, a maintainer will squash-merge your PR.

---

## Issue Reporting

### Bug reports

Please include:
- OpenGradient SDK version (`pip show opengradient`)
- Python version (`python --version`)
- Operating system
- Minimal reproducible example
- Full error traceback

### Feature requests

Describe:
- The use case / problem you're solving
- Your proposed solution (if you have one)
- Any alternatives you've considered

### Good first issues

Look for issues labelled **`good first issue`** — these are scoped to be approachable for new contributors.

---

## Questions?

- Open a [GitHub Discussion](https://github.com/OpenGradient/OpenGradient-SDK/discussions) for general questions.
- Join the [OpenGradient Discord](https://discord.gg/SC45QNNMsB) for real-time help.
- Check the [official docs](https://docs.opengradient.ai/) for SDK reference.
