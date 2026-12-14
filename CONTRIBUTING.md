# Contributing to Glacier.Ecosystem

Thank you for contributing to Glacier.Ecosystem.

## Getting Started

- Python 3.10+ for link, notebook schema, and STE validation

Build and test locally:

```bash
python -m json.tool training/labs/04_full_stack_python_migration.ipynb > /dev/null
```
Open a Pull Request to run `.github/workflows/docs-check.yml` across all Markdown files and lab notebooks.

## Development Workflow

1. Fork the repository on GitHub.
2. Create a feature branch from `main` (`fix/<slug>`, `feat/<slug>`, or `docs/<slug>`).
3. Run the local build and test commands above before opening a Pull Request.
4. Never commit API keys, tokens, `.env` files, or personal local paths.

## Code Standards

- Follow ASD-STE100 precision rules and keep all relative links valid.
- Verify every `.glnb` and `.ipynb` lab conforms to the schema checked in `docs-check.yml`.

## Pull Request Process

1. Open an issue describing the bug or enhancement.
2. Reference the issue in your Pull Request (`Fixes #<number>` or `Closes #<number>`).
3. Verify all GitHub Actions checks pass cleanly.

## License

By contributing, you agree that your contributions are licensed under the MIT License (`LICENSE`).
