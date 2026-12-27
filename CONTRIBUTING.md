# Contributing to Metro-Flow-ML

Thank you for your interest in improving **Metro-Flow-ML**.

## Development Setup

1. Ensure **Python 3.14.7** is installed (`python --version`).
2. Install project and verification dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

3. Review `.editorconfig`, `pyproject.toml`, and `pyrefly.toml` before making
   edits.

## Verification Checklist

Before opening a pull request, verify that all local checks pass cleanly:

```bash
ruff check .
pyrefly check
python -m unittest discover -s tests -v
```

If you modify `metro-flow-ml.ipynb`:

1. Re-run all code cells from top to bottom and ensure `0` errors and `0`
   warnings.
2. Regenerate static figures under `visualizations/` and verify they render
   cleanly.
3. Confirm `tests/test_project.py` passes against the updated artifacts.

## Pull Request Guidelines

- Keep commits focused and descriptive (Conventional Commits style preferred).
- Do not commit secrets, `.env` files, or `.local/` scratchpads.
- Ensure CI (`CI`, `CodeQL`, `Code Scanning`, `Dependency Security`,
  `Security Review`, and `Secret Scanning`) passes on your pull request.
