# Contributing

Create a branch from `master` and open a focused pull request. Discuss significant changes before implementation.

Run the relevant backend and frontend checks:

```sh
uv sync --locked
uv run --locked pytest tests/unit tests/contracts
cd frontend
npm ci
npm run check
```

Run `npm run test:e2e` from `frontend/` for browser or API interaction changes. Update affected documentation and `CHANGELOG.md`.

Use synthetic credentials in tests and keep local `.env` files out of commits.
